# Resource model

> "How big pods are?"

Kubernetes에서 resource란 request, allocate, consume 될 수 있는 자원을 말한다.

*(그러려면 measurable quantities가 필요하다.)*

resource들은 자료형이 존재한다. string으로써, "memory", "CPU" 등

또한 그에 맞는 attribute를 가지고 있다.

DNS의 명명법을 따르도록 되어있다. (ex. configmap/name)

# Storage

## Storage class

adminstrator에게 storage의 "class", "profile"은 무엇인가를 알려주는 방법

백업등의 정책을 결정한다.

`StorageClass` 생성하기

```yaml
apiVersion: v1
# 어떤 Kubernetes API version을 사용할지
kind: StorageClass
# 생성하고 싶은 object. resource(인가?)
metadata:
# 생성한 object를 구별할 metadata생성
  name: standard
provisioner: kubernetes.io/aws-ebs
# internal provisioner. 유명한 클라우드 서비스들은 거의 포함 되어 있다.
# dynamic provisioning에 필요함
# 네이버는 없고, 아코디언도 없다. external 리스트에서도 못 찾음
parameters:
  type: gp2
# 해당 Provisioner에 따른 parameter들, 매 번 찾아다녀야함
reclaimPolicy: Retain
# Delete, Retain. dynamic, static. 모두 가져야 할 정책
mountOptions:
  - debug
# dynamic에서만 사용한다. 자세히는 모르겠음
volumeBindingMode: Immediate
# 볼륨할당. Immediate일 경우, PVC생성과 함께 동적할당됨.
# WaitForFirstConsumer 등 좀 더 효율적이여 보이는 정책도 존재함 docsㄱ
```

### 아코디언에 있던 StorageClass

![image-20190726020047112](http://ww4.sinaimg.cn/large/006tNc79gy1g5cksxiwdij30dx06oabc.jpg)

그냥 로컬일듯

## PersistentVolume

**LifeCycle: Docs.**

Provisioning → Binding → Using → Reclaiming

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv-volume
  labels:
    type: local
    app: postgres
# PV를 사용할 app
spec:
# object(Pod, Deployment, Storage...)마다 요구하는 spec이 다름
# <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/>
# 에서 찾아 다녀야 함
  storageClassName: manual
  capacity:
    storage: 5Gi
    # Volume size
  volumeMode: Filesystem
    # default
  accessModes:
    - ReadWriteMany
    # Many지만, node가 RWO로 mount될 시, RWM과 동시에 mount 될 수 없다.
  hostPath:
    path: "/mnt/data"
	# develop 용이며, static하므로, production 시에는 dynamic 한 방법을 사용하는게 낫다.
```

### 아코디언에 만들어져 있었던 PV들

![image-20190726020017978](http://ww1.sinaimg.cn/large/006tNc79gy1g5cksiz3wrj30p60foacb.jpg)

## PersistentVolumeClaim

PersistentVolume을 사용하기 위한 요구서 같은 느낌.

dynamic provisioner를 가진 storageClass가 있을 경우, PV를 만들지 않고 PVC만 작성해도 된다.(고 본듯함)

```yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: postgres-pv-claim
  labels:
    app: postgres
# 사용할 app
spec:
  storageClassName: manual
# PV에서 만든 그것.
  accessModes:
    - ReadWriteMany
# 이 PVC들은 RWM.
  resources:
    requests:
      storage: 5Gi
```

# Deployment

```yaml
apiVersion: apps/v1
# apps 그룹의 v1 version 사용 (그냥 v1하면 못찾음)
kind: Deployment
# ㅇ
metadata:
  name: postgres
spec:
  replicas: 1
	# 생성할 pod의 수
  template:
	# 생성할 pod 구체적인 설명
    metadata:
      labels:
        app: postgres
    spec:
      containers:
			# 이 pod에 사용될 container들의 list. 
			# 최소 1개이상.
			# 여러개 일 경우 key인 name을 기준으로 merge된다. 안해봐서 모르것음
			# 대충 docker command 에 있던 것들하고 비슷함
      - name: postgres
        image: postgres:10.4
        imagePullPolicy: "IfNotPresent"
        ports:
        - containerPort: 5432
				# 이 pod 가 외부로 데이터를 보낼 port.
				# hostPort, hostIP 등을 통해 여러방면으로 binding 가능 유용할 것 같다.
        envFrom:
        - configMapRef:
            name: postgres-config
						# configMap resource. db 이름, 아이디, 비번 적었던 것
        volumeMounts:
        - mountPath: /var/lib/postgresql/data
					# postgresql 기본 디비 디렉토리
					# https://hub.docker.com/_/postgres
          name: postgredb
      volumes:
      - name: postgredb
        persistentVolumeClaim:
					# 아까 만든 PVC 사용, PV는 여기서 적어줄 필요X
					# GCE, Azure등 사용할 시 적어줄 필드 많아보임
          claimName: postgres-pv-claim
  selector:
	# selector 로 deployment app 매칭 안해주면 뭐라함
    matchLabels:
      app: postgres
```



### In accordion

대부분의 field 들이 매핑되어 있음 GUI로 조작이 가능 할 듯 함

```yaml
apiVersion: v1
kind: List
items:
- apiVersion: apps/v1beta1
  kind: Deployment
  metadata:
    ### application and namespace name
    name: {{ appName }}
    namespace: {{ projectName }}
    ### labels
    labels:
    {%- for label in labels %}
      {{ label.key }}: {{ label.value }}
    {%- endfor %}
  spec:
    ### replicas
    replicas: {{ replicas }}
    selector:
      matchLabels:
        task: {{ appName }}
    strategy:
      type: {{ updateStrategy }}
    minReadySeconds: 10
    template:
      metadata:
        labels:
          task: {{ appName }}
      spec:
        ### node selector
        nodeSelector:
        {%- for selector in nodeSelectors %}
          {{ selector.key }}: {{ selector.value }}
        {%- endfor %}
        imagePullSecrets:
        - name: accordion-docker-registry
        containers:
        ##### app container (don't change name) #####
        - name: app
          image: nginx
          imagePullPolicy: {{ imagePullPolicy }}
          ### command and args
          command: [{%- if commands|length == 0 %}{%- endif %}{%- for command in commands %}"{{ command }}"{{ "," if not loop.last }}{%- endfor %}]
          args: [{%- if arguments|length == 0 %}{%- endif %}{%- for argument in arguments %}"{{ argument }}"{{ "," if not loop.last }}{%- endfor %}]
          ### ports
          ports:
          {%- if containerPorts|length == 0 %}
          - name: http-port
            containerPort: 8080
            protocol: TCP
          {%- endif %}
          {%- for port in containerPorts %}
          - name : {{ port.name }}
            containerPort: {{ port.targetPort }}
            protocol: {{ port.protocol }}
          {%- endfor %}
          ### environment variables
          env:
          {%- for env in environments %}
          - name: {{ env.name }}
            value: {{ env.value }}
          {%- endfor %}
          ### resource quota
          resources:
            requests:
              cpu: {{ requestCPU }}
              memory: {{ requestMEM }}
              {%- if hasGpu %}
              nvidia.com/gpu: {{ requestGPU }}
              {%- endif %}
            limits:
              cpu: {{ limitCPU }}
              memory: {{limitMEM }}
              {%- if hasGpu %}
              nvidia.com/gpu: {{ limitGPU }}
              {%- endif %}
          ### liveness probe
          {%- if livenessType != 'NoneType' %}
          livenessProbe:
            {%- if livenessType == 'ExecType' %}
            exec:
              command:
              {%- for command in livenessExecCommand %}
              - {{ command }}
              {%- endfor %}
            {%- elif livenessType == 'httpGetType' %}
            httpGet:
              scheme: {{ livenessHttpGetScheme }}
              port: {{ livenessHttpGetPort }}
              path: {{ livenessHttpGetPath }}
              httpHeaders:
              {%- for header in livenessHttpGetHeaders %}
              - name: {{ header.name }}
                value: {{ header.value }}
              {%- endfor %}
            {%- elif livenessType == 'tcpSocketType' %}
            tcpSocket:
              port: {{ livenessTcpSocketPort }}
            {%- endif %}
            initialDelaySeconds: {{ livenessInitialDelaySeconds }}
            timeoutSeconds : {{ livenessTimeoutSeconds }}
            periodSeconds: {{ livenessPeriodSeconds }}
            successThreshold : {{ livenessSuccessThreshold }}
            failureThreshold : {{ livenessFailureThreshold }}
          {%- endif %}
          ### readness probe
          {%- if readinessType != 'NoneType' %}
          readinessProbe:
            {%- if readinessType == 'ExecType' %}
            exec:
              command:
              {%- for command in readinessExecCommand %}
              - {{ command }}
              {%- endfor %}
            {%- elif readinessType == 'httpGetType' %}
            httpGet:
              scheme: {{ readinessHttpGetScheme }}
              port: {{ readinessHttpGetPort }}
              path: {{ readinessHttpGetPath }}
              httpHeaders:
              {%- for header in readinessHttpGetHeaders %}
              - name: {{ header.name }}
                value: {{ header.value }}
              {%- endfor %}
            {%- elif readinessType == 'tcpSocketType' %}
            tcpSocket:
              port: {{ readinessTcpSocketPort }}
            {%- endif %}
            initialDelaySeconds: {{ readinessInitialDelaySeconds }}
            timeoutSeconds : {{ readinessTimeoutSeconds }}
            periodSeconds: {{ readinessPeriodSeconds }}
            successThreshold : {{ readinessSuccessThreshold }}
            failureThreshold : {{ readinessFailureThreshold }}
          {%- endif %}
          ### volume mounts
          volumeMounts:
          {%- for volume in volumes %}
          - name: {{ volume.name }}
            mountPath: {{ volume.mount }}
          {%- endfor %}
          {%- for userDefVar in userDefVars %}
          - name: {{ userDefVar.vol }}
            mountPath: {{ userDefVar.mount }}
            {%- if userDefVar.key != '' %}
            subPath: {{ userDefVar.key }}
            {%- endif %}
          {%- endfor %}
        ### volumes
        volumes:
        {%- for volume in volumes %}
        - name: {{ volume.name }}
          persistentVolumeClaim:
            claimName: {{ volume.name }}
        {%- endfor %}
        {%- for userDefVar in userDefVars %}
        - name: {{ userDefVar.vol }}
          configMap:
            name: {{ userDefVar.name }}
        {%- endfor %}
```

# Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    app: postgres
spec:
  type: NodePort
  # 나중에 포트 정리하기
  ports:
  - port: 5432
  selector:
    app: postgres
```



# kubectl get services

![](http://ww1.sinaimg.cn/large/006tNc79gy1g5ckq4ow0aj30gk00ndfw.jpg)

적절한 client로 접속하면 될 것 같다.

# References

https://kubernetes.io/docs/concepts/storage/persistent-volumes/#types-of-persistent-volumes

https://kubernetes.io/docs/concepts/storage/storage-classes/

https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/#create-a-persistentvolume

https://severalnines.com/blog/using-kubernetes-deploy-postgresql

https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/

https://stackoverflow.com/questions/48582951/deployment-invalid-spec-template-metadata-labels-invalid-value

https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment

https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.15/#podspec-v1-core

https://github.com/kubernetes/dashboard/issues/1603