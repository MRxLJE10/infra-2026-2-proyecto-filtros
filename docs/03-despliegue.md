# 03. Despliegue

El mismo par de imágenes (trabajador y despachador) se despliega de dos formas:
en una sola máquina con Docker Compose y en un clúster de Kubernetes en AWS (EKS). En
las dos se mide el throughput del lote con la misma cadena,
`gris,gaussiano,sobel,otsu`, y el resultado va a `mediciones/servicio.csv`.

## 1. Despliegue local con Docker Compose

### Una sola orden

Desde la raíz del repositorio:

```console
$ docker compose -f deploy/local/docker-compose.yml up --build --scale trabajador=4
```

Eso construye las dos imágenes, escribe el lote, levanta cuatro trabajadores,
espera a que estén sanos y corre el despachador. El despachador termina con una
línea como esta:

```
despachador RESULTADO entorno=local trabajadores=4 concurrencia=4 imagenes=16 segundos=... throughput=... img/s
```

Los trabajadores quedan arriba hasta `Ctrl-C` o
`docker compose -f deploy/local/docker-compose.yml down`.

### Qué levanta el Compose

| Servicio | Imagen | Papel |
|---|---|---|
| `generador` | la del trabajador | Corre `generar_lote.sh`: escribe `LOTE_N` imágenes de `LOTE_ANCHO`x`LOTE_ALTO` en el volumen `lote` y termina. |
| `trabajador` | `trabajador/Dockerfile` | El servidor HTTP. Se escala con `--scale`. No publica puertos al anfitrión. Su `healthcheck` consulta `/readyz`. |
| `despachador` | `despachador/Dockerfile` | `depends_on` con `service_completed_successfully` sobre el generador y `service_healthy` sobre los trabajadores, así que no arranca antes de tiempo. |
| `trabajador-manual` | la del trabajador | Solo con `--profile manual`: un trabajador con el puerto 8080 publicado para probar con `curl`. |

La imagen del trabajador tiene dos etapas. La primera, `debian:bookworm-slim` con
`g++` y `make`, compila `motor` y `generar` con las banderas del Makefile
(`-std=c++17 -O2 -Wall -Wextra -fopenmp`). La segunda, `python:3.12-slim-bookworm`,
recibe solo los dos binarios, `libgomp1`, `app.py` y `generar_lote.sh`, y corre
como un usuario sin privilegios. Las dos etapas usan la misma Debian, así que el
motor enlaza con la misma `libstdc++` con la que se compiló. La construcción
falla si el binario no arranca dentro de la imagen final.

### Medición local

```console
$ bash deploy/local/medir.sh          # 1 y 4 trabajadores, 3 corridas de cada uno
```

El script construye las imágenes, escribe el lote una vez y, para cada número de
trabajadores, levanta las réplicas con `--wait`, corre el despachador tres veces y
agrega una fila por corrida a `mediciones/servicio.csv`. La concurrencia del
despachador es igual al número de trabajadores: cada uno tiene siempre una imagen
en proceso, sin colas.

**Máquina de medición.**

| Campo | Valor |
|---|---|
| Equipo | Lenovo IdeaPad Slim 3 15AMN8 (portátil, conectado a la corriente) |
| Procesador | AMD Ryzen 5 7520U, 1 socket, 8 procesadores lógicos |
| Memoria | 12 GiB |
| Sistema | Ubuntu 26.04.1 LTS, nativo (sin máquina virtual) |
| Docker | 29.10.1 |

Esta máquina no es ninguna de las dos de [02-motor.md](./02-motor.md), así que los
tiempos por imagen de aquí no se comparan directamente con los de esa sección.

**Lote.** 16 imágenes PPM de 2048x2048 (12 MiB cada una), generadas por `generar`.

**Resultados.** Tres corridas de cada configuración con `medir.sh`; las filas
están en `mediciones/servicio.csv`.

| Trabajadores | Concurrencia | Corridas (s) | Mediana (s) | Throughput (img/s) | Aceleración frente a 1 |
|---|---|---|---|---|---|
| 1 | 1 | 1.986, 1.929, 1.707 | 1.929 | 8.29 | 1.00 |
| 4 | 4 | 1.642, 1.560, 1.579 | 1.579 | 10.13 | 1.22 |

Una corrida con `docker compose up --scale trabajador=4`, antes de `medir.sh`, dio
1.787 s; fue la primera después de construir las imágenes y no se cuenta. Su log
muestra el reparto, 4 imágenes por trabajador, y el tiempo del motor de cada
imagen (`X-Tiempo-Ms`), entre 314 y 393 ms.

Hay que leer esta tabla sabiendo que los cuatro trabajadores comparten los mismos
núcleos. Cada trabajador sin límite de CPU corre el motor con tantos hilos como
núcleos ve, así que con 4 trabajadores hay hasta cuatro motores compitiendo por la
misma CPU. La ganancia que sí se puede esperar viene de solapar las partes que no
usan todos los núcleos: la parte secuencial de cada imagen (lectura, escritura,
Otsu), la copia por HTTP y el tiempo de Python.

Eso es lo que muestran los números. Con 1 trabajador, cada imagen tarda en
promedio 121 ms de pared (1.929 s / 16) con el motor usando los 8 hilos. Con 4
trabajadores, el motor tarda entre 314 y 393 ms por imagen, unas tres veces más,
porque cada uno tiene en la práctica dos de los ocho hilos. El throughput sube
solo un 22 %: los cuatro motores se reparten la misma CPU y lo que se gana es
llenar los huecos que deja cada uno.

## 2. Despliegue en la nube con Kubernetes (Amazon EKS)

### Manifiestos (`deploy/nube/`)

| Archivo | Recurso | Detalle |
|---|---|---|
| `eksctl-cluster.yaml` | `ClusterConfig` de eksctl | El clúster: 3 nodos `m5.xlarge` en subredes privadas, proveedor OIDC y el complemento `aws-ebs-csi-driver` con su propio rol de IAM. Lo usa `cluster.yml`; no es un recurso de `kubectl`. |
| `storageclass-gp3.yaml` | `StorageClass gp3` | Discos EBS gp3 cifrados, creados por el controlador de EBS en la zona del pod (`WaitForFirstConsumer`) y borrados con el PVC (`reclaimPolicy: Delete`). |
| `configmap.yaml` | `ConfigMap filtros-config` | Variables de los dos componentes y del lote. Se inyecta con `envFrom` en todos los contenedores. |
| `deployment-trabajador.yaml` | `Deployment trabajador` | 3 réplicas. Sonda de vida en `/healthz` y de preparación en `/readyz`. `requests` y `limits` de 2 CPU (QoS *Guaranteed*), 512 MiB pedidos y 1 GiB de límite. Reparto entre nodos con `topologySpreadConstraints`. Actualización de a una réplica (`maxSurge: 0`), porque una réplica extra no cabe en un nodo ocupado. Usuario 10001, sin escalamiento de privilegios. |
| `service-trabajador.yaml` | `Service trabajador` | `ClusterIP` en el puerto 8080; solo se alcanza desde dentro del clúster. |
| `pvc.yaml` | `PersistentVolumeClaim lote` | 5 GiB `ReadWriteOnce` de clase `gp3`. Solo lo monta el Job. |
| `job-despachador.yaml` | `Job despachador` | `initContainer` con la imagen del trabajador que escribe el lote en el PVC; luego el despachador. `backoffLimit: 0` para que una falla no se repita en silencio. `fsGroup: 10001` para poder escribir en el disco. |

Las imágenes en los manifiestos son marcadores (`IMAGEN_TRABAJADOR`,
`IMAGEN_DESPACHADOR`), igual que el nombre y la región en `eksctl-cluster.yaml`.
Los flujos los reemplazan en una copia; los archivos versionados no cambian y nada
se aplica a mano.

**Por qué 2 CPU y `HILOS=2`.** Dentro de un contenedor, `os.sched_getaffinity` y
OpenMP ven todos los núcleos del nodo, no el límite del pod. Si el motor abriera
4 hilos con un límite de 2 CPU, el kernel lo estrangularía por cuotas de CFS y el
tiempo sería peor que con 2 hilos. Por eso `HILOS` se fija en el ConfigMap igual
al límite. Pedir lo mismo que el límite hace al pod *Guaranteed*: el planificador
le reserva los dos núcleos y nadie se los quita a mitad de una imagen.

**Por qué el lote se genera dentro del Job.** El lote tiene que estar en el PVC
antes de que corra el despachador. Subirlo con `kubectl cp` sería un paso a mano;
generarlo con el mismo `generar` del motor, en un `initContainer`, hace que la
corrida sea reproducible y quede toda en YAML.

### Flujos de GitHub Actions

| Flujo | Disparo | Qué hace |
|---|---|---|
| `.github/workflows/ci.yml` | cada push y PR | Compila con `-Wall -Wextra`, corre las pruebas y analiza con SonarQube (ver 02-motor.md). |
| `.github/workflows/cluster.yml` | manual, `accion=crear` o `eliminar` | Crea los repositorios de ECR y el clúster con eksctl; o borra el PVC, el clúster y los repositorios, y deja la evidencia del apagado. |
| `.github/workflows/deploy.yml` | manual, `replicas=3` o `1` | Publica las imágenes, aplica los manifiestos, espera el rollout y corre el Job. |

Pasos de `deploy.yml`:

1. `aws-actions/configure-aws-credentials` cambia el token OIDC de la corrida
   por credenciales temporales del rol `AWS_ROLE_ARN`. Si ese secreto no existe,
   usa las llaves `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` (y
   `AWS_SESSION_TOKEN` si son temporales).
2. `amazon-ecr-login` inicia sesión en el registro de la cuenta y
   `aws eks update-kubeconfig` escribe el kubeconfig del clúster.
3. Se construyen las dos imágenes y se publican en
   `CUENTA.dkr.ecr.REGION.amazonaws.com/filtros/{trabajador,despachador}:${{ github.sha }}`.
   Cada despliegue queda atado a un commit exacto.
4. Se copian los manifiestos, se reemplazan las imágenes y, según la entrada
   `replicas`, las réplicas del Deployment y `NUM_TRABAJADORES` y `CONCURRENCIA`
   del ConfigMap.
5. `kubectl apply` del StorageClass, el ConfigMap, el PVC, el Service y el
   Deployment, y luego `kubectl rollout status deployment/trabajador`, que falla
   el flujo si las réplicas no quedan listas.
6. Se borra el Job anterior, se aplica el nuevo, se espera a que termine y se
   imprimen los logs del generador y del despachador.
7. El resumen de la corrida muestra la línea `RESULTADO` y la fila lista para
   copiar a `mediciones/servicio.csv`.

Todas las acciones están fijadas al SHA completo de su commit, como en `ci.yml`,
y eksctl se descarga en una versión fija y se verifica contra su suma SHA-256.

### Preparación de la cuenta (una sola vez)

Esto configura la identidad con la que GitHub entra a AWS, no el clúster. Se
corre en **AWS CloudShell** (el ícono `>_` de la barra superior de la consola),
en la región donde va a quedar el clúster:

```bash
REPO_GH=MRxLJE10/infra-2026-2-proyecto-filtros
CUENTA=$(aws sts get-caller-identity --query Account --output text)

# 1. Proveedor OIDC de GitHub (una vez por cuenta; si ya existe, este paso falla y no pasa nada)
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com

# 2. Rol que solo pueden asumir las corridas de este repositorio
cat > confianza.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::${CUENTA}:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {"token.actions.githubusercontent.com:aud": "sts.amazonaws.com"},
      "StringLike":   {"token.actions.githubusercontent.com:sub": [
        "repo:MRxLJE10@166876955/infra-2026-2-proyecto-filtros@1462033844:*",
        "repo:${REPO_GH}:*"
      ]}
    }
  }]
}
JSON
aws iam create-role --role-name github-despliegue-filtros \
  --assume-role-policy-document file://confianza.json \
  --max-session-duration 7200

# 3. Permisos. eksctl crea VPC, roles de IAM, pilas de CloudFormation y el
#    clúster, así que necesita permisos amplios.
aws iam attach-role-policy --role-name github-despliegue-filtros \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws iam get-role --role-name github-despliegue-filtros --query Role.Arn --output text
```

El último comando imprime el ARN del rol. En GitHub, *Settings > Secrets and
variables > Actions*:

| Tipo | Nombre | Valor |
|---|---|---|
| Secreto | `AWS_ROLE_ARN` | el ARN que imprimió el bloque anterior |
| Secretos (alternativa) | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | solo si no se puede crear el rol (por ejemplo, en una cuenta de laboratorio) |
| Variable | `AWS_REGION` | `us-east-1` |
| Variable | `EKS_CLUSTER` | `filtros` |

Ninguna credencial queda en el repositorio: GitHub emite un token OIDC de corta
vida por corrida, AWS lo cambia por credenciales temporales del rol, y la
condición sobre `sub` impide que otro repositorio asuma ese rol.

**El formato de `sub` incluye identificadores numéricos.** La primera corrida
falló con `Not authorized to perform sts:AssumeRoleWithWebIdentity`. El evento de
CloudTrail mostró que GitHub presenta el sujeto con el id del dueño y el del
repositorio, `repo:MRxLJE10@166876955/infra-2026-2-proyecto-filtros@1462033844:ref:refs/heads/main`,
y no `repo:MRxLJE10/infra-2026-2-proyecto-filtros:...`. La condición acepta los
dos formatos. Los números no cambian si se renombra el usuario o el repositorio,
así que la regla sigue apuntando al mismo repositorio.

Sobre `AdministratorAccess`: eksctl necesita crear roles de IAM, redes y pilas de
CloudFormation, y una política mínima para eso es larga y frágil. Se aceptó ese
alcance porque el rol solo lo puede asumir este repositorio y la cuenta es del
curso. Al terminar el proyecto se borra el rol.

Si se quiere ver los pods desde la consola de EKS con el usuario propio, hay que
darle acceso al clúster a ese usuario: *EKS > filtros > Access > Create access
entry*, con la política `AmazonEKSClusterAdminPolicy`. Es solo para mirar; nada se
cambia desde ahí.

### Orden de una sesión de medición

1. Actions > **Clúster EKS** > `accion=crear`. Tarda de 15 a 20 minutos.
2. Actions > **Despliegue EKS** > `replicas=3`. Copiar la fila del resumen a
   `mediciones/servicio.csv`.
3. Actions > **Despliegue EKS** > `replicas=1`. Copiar la fila.
4. Repetir 2 y 3 dos veces más para tener tres corridas de cada una.
5. Actions > **Clúster EKS** > `accion=eliminar`. Guardar el resumen como evidencia.

### Clúster

| Campo | Valor |
|---|---|
| Servicio | Amazon EKS, región `us-east-1`, creado con eksctl |
| Nodos | Grupo administrado `trabajo`: 3 x `m5.xlarge` (4 vCPU, 16 GiB), disco gp3 de 30 GiB, subredes privadas |
| Red | VPC propia creada por eksctl, con un NAT gateway para salir a ECR |
| Versión de Kubernetes | 1.37 (la versión por defecto de EKS que eligió eksctl); nodos en v1.37.3-eks, Amazon Linux 2023, containerd 2.3.7 |

Resumen de la corrida de creación (`eksctl get cluster` y `kubectl get nodes`):

```
NAME     VERSION  STATUS  CREATED               VPC
filtros  1.37     ACTIVE  2026-12-13T20:04:59Z  vpc-0101d272c689f350d

NAME                              STATUS   VERSION               INTERNAL-IP       OS-IMAGE
ip-192-168-104-138.ec2.internal   Ready    v1.37.3-eks-ea69a9e   192.168.104.138   Amazon Linux 2023.12.20261209
ip-192-168-121-60.ec2.internal    Ready    v1.37.3-eks-ea69a9e   192.168.121.60    Amazon Linux 2023.12.20261209
ip-192-168-67-104.ec2.internal    Ready    v1.37.3-eks-ea69a9e   192.168.67.104    Amazon Linux 2023.12.20261209
```

Se eligió `m5.xlarge` y no una `t3.xlarge`, que es más barata, porque las t3
tienen CPU con créditos de ráfaga: con el motor corriendo sin parar los créditos
se gastan y la CPU baja de velocidad (o se cobra aparte en modo *unlimited*), y la
medición deja de ser comparable. Con 2 CPU pedidas por réplica, en cada nodo cabe
una sola, así que las tres réplicas quedan en tres nodos distintos.

### Medición en la nube

Dos corridas de cada configuración, alternadas (3, 1, 3, 1) sobre el mismo
clúster y el mismo commit (`bac6fee`), con el lote de 16 imágenes de 2048x2048.
Las filas están en `mediciones/servicio.csv`.

| Corrida de `deploy.yml` | Réplicas | Concurrencia | Segundos | Throughput (img/s) |
|---|---|---|---|---|
| [#2](https://github.com/MRxLJE10/infra-2026-2-proyecto-filtros/actions/runs/49160053645) | 3 | 6 | 1.366 | 11.71 |
| [#3](https://github.com/MRxLJE10/infra-2026-2-proyecto-filtros/actions/runs/49160596656) | 1 | 2 | 3.032 | 5.28 |
| [#4](https://github.com/MRxLJE10/infra-2026-2-proyecto-filtros/actions/runs/49160930491) | 3 | 6 | 1.528 | 10.47 |
| [#5](https://github.com/MRxLJE10/infra-2026-2-proyecto-filtros/actions/runs/49161197090) | 1 | 2 | 2.851 | 5.61 |

| Réplicas | Segundos (promedio de 2) | Throughput (img/s) | Aceleración frente a 1 | Eficiencia |
|---|---|---|---|---|
| 1 | 2.942 | 5.44 | 1.00 | 100 % |
| 3 | 1.447 | 11.06 | 2.03 | 68 % |

Con dos corridas por configuración, la mediana es el promedio. Entre las dos
corridas de una misma configuración el tiempo varió entre 6 % y 12 %: el lote
completo dura apenas uno a tres segundos, así que una conexión lenta o un pod que
recibe dos imágenes seguidas pesa bastante en el total.

La aceleración de 2.03 con 3 réplicas queda por debajo de 3 por tres razones que
se ven en el diseño:

- **Reparto aleatorio.** kube-proxy elige un pod al azar por cada conexión nueva.
  Con 16 imágenes y 3 réplicas, lo normal es que una réplica reciba 6 o 7 y otra
  4 o 5; el lote termina cuando acaba la más cargada.
- **Lote corto.** Con 3 réplicas cada una procesa unas 5 imágenes. El tiempo fijo
  del despachador (leer los archivos, abrir conexiones, la última imagen que
  queda sola) es una fracción grande de 1.4 segundos.
- **Transferencia.** Cada imagen son 12 MiB de ida y 4 MiB de vuelta por la red
  del clúster, que con 1 réplica se reparten en el tiempo y con 3 se juntan en el
  único pod del despachador.

Evidencia del rollout (`kubectl get pods -o wide` del log de `deploy.yml`):

```
$ kubectl get pods -l app.kubernetes.io/name=trabajador -o wide   # corrida #2
NAME                          READY   STATUS    RESTARTS   AGE    IP                NODE
trabajador-7d87d7b578-6fm94   1/1     Running   0          75s    192.168.86.204    ip-192-168-67-104.ec2.internal
trabajador-7d87d7b578-gpvss   1/1     Running   0          111s   192.168.122.3     ip-192-168-104-138.ec2.internal
trabajador-7d87d7b578-v2hq5   1/1     Running   0          38s    192.168.117.195   ip-192-168-121-60.ec2.internal
```

### Gasto del crédito

El clúster estuvo arriba unos 52 minutos: desde su creación a las 20:04:59 UTC,
pasando por las cuatro de `deploy.yml` (20:30 a 20:42 UTC), hasta el apagado a las
20:57 UTC. Estimación con los precios de `us-east-1`:

| Concepto | Horas | Costo estimado (USD) |
|---|---|---|
| Plano de control de EKS | ~1 | 0.10 |
| 3 nodos `m5.xlarge` (EC2) | ~1 | 0.58 |
| NAT gateway | ~1 | 0.05 |
| Discos EBS (nodos y PVC), ECR y tráfico | | < 0.05 |
| **Total** | | **~0.80** |

**[PENDIENTE: reemplazar por el valor real de Billing and Cost Management > Bills
cuando AWS lo publique, normalmente al día siguiente.]**

Como referencia, en `us-east-1` el plano de control de EKS cuesta 0.10 USD por
hora, cada `m5.xlarge` unos 0.19 USD por hora y el NAT unos 0.045 USD por hora:
el clúster completo ronda los 0.75 USD por hora, sin contar el tráfico.

### Apagado del clúster

El clúster se elimina con Actions > **Clúster EKS** > `accion=eliminar`. Antes de
borrar el clúster el flujo borra el Job y el PVC y espera a que el controlador de
EBS elimine el disco; un disco que queda huérfano después de borrar el clúster
sigue cobrando. Luego `eksctl delete cluster` borra los nodos, el plano de
control, el NAT y la VPC, y el flujo borra los repositorios de ECR. Al final lista
clústeres, instancias, discos, NAT gateways y pilas de CloudFormation del
clúster: todas las listas deben quedar vacías.

Evidencia, del resumen de la corrida
[`cluster.yml` eliminar](https://github.com/MRxLJE10/infra-2026-2-proyecto-filtros/actions/runs/49161488063):

```
Evidencia del apagado
Fecha: 2026-12-13 20:57:44 UTC, región us-east-1

Clústeres de EKS (aws eks list-clusters)
--------------
|ListClusters|
+------------+

Instancias EC2 del clúster que no están terminadas
(fin de la lista)

Discos EBS del clúster
(fin de la lista)

NAT gateways activos del clúster
(fin de la lista)

Pilas de CloudFormation de eksctl que siguen vivas
(fin de la lista)
```

El clúster estuvo arriba desde la corrida de creación hasta las 20:57 UTC.
Lo único que queda en la cuenta es el proveedor OIDC de GitHub y el rol
`github-despliegue-filtros`, que no cobran; se borran al cerrar el proyecto con
`aws iam detach-role-policy`, `aws iam delete-role` y
`aws iam delete-open-id-connect-provider`.
