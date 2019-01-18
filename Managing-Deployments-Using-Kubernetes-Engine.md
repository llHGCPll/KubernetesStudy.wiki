# Managing Deployments Using Kubernetes Engine

[Managing Deployments Using Kubernetes Engine](https://www.qwiklabs.com/focuses/639?parent=catalog)

## Learn about the deployment object
지금까지 쿠버네티스로 이미지 실행시켰던게 deployment이다


```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: auth
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: auth
        track: stable
```

replicas에 복제할 생성 수를 넣어 줄 수 있다 

```
kubectl create -f deployments/auth.yaml
```

auth 생성

```
kind: Service
apiVersion: v1
metadata:
  name: "auth"
spec:
  selector:
    app: "auth"
  ports:
    - protocol: "TCP"
      port: 80
      targetPort: 80
```

service 생성해야 한다   
포트 80:80을 연결한다  
selector에는 app: "auth"이다   
auth deployment 생성시 yaml에도 같은 내용이다    

```
kubectl create secret generic tls-certs --from-file tls/
kubectl create configmap nginx-frontend-conf --from-file=nginx/frontend.conf
kubectl create -f deployments/frontend.yaml
kubectl create -f services/frontend.yaml
```

명령어가 한번에 많이 나오지만 
```
deployments/frontend.yaml
services/frontend.yaml
```
이 부분만 집중하자

```
    spec:
      containers:
        - name: nginx
          image: "nginx:1.9.14"
          lifecycle:
            preStop:
              exec:
```

deployment/frontend는 nginx를 실행한다

```
kind: Service
apiVersion: v1
metadata:
  name: "frontend"
spec:
  selector:
    app: "frontend"
  ports:
    - protocol: "TCP"
      port: 443
      targetPort: 443
  type: LoadBalancer
```

service/frontend.yaml 은 LoadBalancer 서비스를 만든다   
LoadBalancer를 만들면 curl을 통해서 EXTERNAL-IP로 요청을 보낼 수 있게 된다   
포트는 443:443을 사용한다   

```
kubectl get services frontend
curl -ks https://<EXTERNAL-IP>
```

## Scale a Deployment

```
kubectl scale deployment hello --replicas=5
kubectl scale deployment hello --replicas=3
```

replica 개수를 증가, 감소 가능하다
``kubectl get pods``를 계속 실행하면 변경되는 것이 보인다

## Rolling update
![](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/b9ce83f6343906592ff307ff71c11c4f7e4bc9f2831f3ee4169b08e281d499bd.png)

서버 코드가 업데이트 됬을때 조금씩 서버를 업데이트하는 것이다

```
kubectl edit deployment hello

편집기에서 저장하면 업데이트 된 배포가 클러스터에 저장되고 Kubernetes는 롤링 업데이트를 시작합니다.
```

명령어 없이 자동으로 된다

## Create a canary deployment
![](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/a92ae020fe45c962846f03a4dcf30f0002c9b50a09a04a6024c5706ae65a668c.png)

테스트용 서버를 구성해서 사용하는 내용이다

### Canary deployments in production - session affinity

```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: hello-canary
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: hello
        track: canary
        # Use ver 1.0.0 so it matches version on service selector
        version: 1.0.0
    spec:
      containers:
        - name: hello
          image: kelseyhightower/hello:2.0.0
          ports:
            - name: http
              containerPort: 80
            - name: health
              containerPort: 81
```

canary는 라벨의 버전만 1.0.0 이다 

```
spec:
  sessionAffinity: ClientIP
  selector:
    app: "hello"
  ports:
    - protocol: "TCP"
      port: 80
      targetPort: 80
```

`sessionAffinity: ClientIP`가 추가되면 내부에서만 사용 가능한듯