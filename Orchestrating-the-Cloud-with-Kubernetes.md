[Orchestrating the Cloud with Kubernetes 요약 겸 정리](https://www.qwiklabs.com/focuses/557?parent=catalog)

목표
* Kubernetes의 배포 및 서비스를 사용하여 응용 프로그램을 마이크로 서비스로 전환하십시오.

배포와 서비스를 잘 사용하는 것이 목표인듯

## Quick Kubernetes 데모
이부분은 이전에 했던 내용과 유사함

## Pods
![kube pods](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/b73bcce701677c046738d0175fdea7cfc3a0a8e6b58a1c7a90293e7a531a91fc.jpg)

여기 속에서 도커 이미지 돌린다는 내용<br/>
디스크 볼륨도 사용한다

같은 서버(IP)안에서 돌리고 있으니 이미지의 IP가 같다 (포트는 다르게 할듯)

## Creating Pods

```
apiVersion: v1
kind: Pod
metadata:
  name: monolith
  labels:
    app: monolith
spec:
  containers:
    - name: monolith
      image: kelseyhightower/monolith:1.0.0
      args:
        - "-http=0.0.0.0:80"
        - "-health=0.0.0.0:81"
        - "-secret=secret"
      ports:
        - name: http
          containerPort: 80
        - name: health
          containerPort: 81
      resources:
        limits:
          cpu: 0.2
          memory: "10Mi"
```

kubectl로 실행할때는 yaml 파일에 정의해서 가능하다 

spec 부분에 컨테이너 이름을 입력한다 <br/>
containers 이름처럼 여러개 만들어도 된다

image 부분은 도커 이미지 입력<br/>
port는 80 사용하는듯

## Interacting with Pods
만들었으니 요청을 보내보자

```
In the 2nd terminal, run this command to set up port-forwarding:

kubectl port-forward monolith 10080:80

Now in the 1st terminal start talking to your pod using curl:

curl http://127.0.0.1:10080
```

포트 포워딩 실행하고 요청을 보낸다 <br/>
토큰 발급받고 요청 보내는 내용 😉 


## Services
![Pod Service](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/260d13ff7dba012c2a783d6f0143c1587e70d43ff4a199facf9990e4cb9bc0bf.jpg)

Pod을 여러개 만들었을때 관리하는 방법에 대한 내용이다

```
kind: Service
apiVersion: v1
metadata:
  name: "monolith"
spec:
  selector:
    app: "monolith"
    secure: "enabled"
  ports:
    - protocol: "TCP"
      port: 443
      targetPort: 443
      nodePort: 31000
  type: NodePort
```

selector 부분에 해당하는 pod에 적용된다 <br/>
목표하는 바는 내부 pod의 443 포트를 위에서 만들었던 방화벽 포트로 연결하는 것이다 <br/>
방화벽 포트를 열었을 경우 curl 같은 http 요청이 가능해진다

```
먼저 노드 중 하나에 대한 외부 IP 주소를 가져옵니다.

gcloud compute instances list

이제 curl다음을 사용하여 보안 - 단일체 서비스를 시도해보십시오 .

curl -k https://<EXTERNAL_IP>:31000

어 오! 시간 초과되었습니다. 무슨 일있어?
```

요청이 안보내진다

![](https://github.com/llHGCPll/KubernetesStudy/blob/master/Orchestrating%20the%20Cloud%20with%20Kubernetes/app.PNG?raw=true)

터미널에서 보이는 것처럼 라벨이 지정되지 않아서 그렇다

1. 라벨 붙여주기 전에는 어떻게 되어 있는지 궁금하다
2. monolith 서비스의 selecotr 부분에서 secure 부분을 삭제하고 서비스를 생성했으면 요청이 제대로 갔을까?

## Deploying Applications with Kubernetes
