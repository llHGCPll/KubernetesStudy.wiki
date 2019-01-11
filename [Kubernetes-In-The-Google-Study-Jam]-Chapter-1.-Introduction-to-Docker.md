# Chapter 1. Hello Node Kubernetes

## 개요
이번 실험실의 목표는 당신이 개발한 코드를 Kubernetes 엔진에서 작동하는 Kubernetes에서 실행되는 복제된 어플리케이션으로 바꾸는 것이다.
이번 실험실에서 코드는 noje.js로 만들어진 간단한 Hello World 가 될 것이다. 

아래의 그림은 이 실험실의 다양한 동작을 보여준다. 이 조각들이 어떻게 서로 맞춰지는가를 이해하는데 도움을 준다.
그림을 실험을 진행하면서 레퍼런스로 사용하길 바란다. 여러분의 실험이 끝날 때 쯤 모든게 이해갈 것이다. 그러니 지금은 자유롭게 무시하고 넘어가도 된다.

![](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/641fcb4eefdf381baeeecbda634fe27abfd2bdb25d7c5dcbadbff9c285de79c2.png)

Kubernetes는 다양한 환경에서 실행할 수 있는 오픈소스 프로젝트이다. 멀티 노드 클러스터를 가진 고성능의 노트북도 가능하고, 배치가 전제되어 있는 공용 클라우드 환경에서도 가능하고, 가상 머신에서도 실행이 가능하다.
이 실험실의 목적상 Kubernetes를 환경 관리자로 사용하는 것은 개발환경 설정의 셋팅 보다는 Kubernetes를 체험하는데에 더 많이 집중할 수 있도록 해줄 것이다.

### 배울 것들
* Node.js 서버 구축하기
* Docker container image 생성하기
* container cluster 생성하기
* Kubernetes pod 생성하기
* 여러분의 서비스를 확장하기

## 사전 지식
* vi, emacs,nano와 같은  표준 Linux 텍스트 에디터를 알고 있는 것이 도움이 될 것이다.

core의 컨셉을 습득하기 위해서 직접 코딩하는 것을 권장드립니다. 많은 실험에서 커맨드가 필요한 코드 블록을 포함할 것이다. 여러분은 손쉽게 명령어를 복사 붙여넣기 할 수 있습니다. 

## cluster 생성하기

cluster는 구글이 호스팅하는 Kubernetes master API server와 woker nodes 세트로 구성되어 있다. woker nodes는 가상의 계산 머신이다.

> cluster 생성을 위해 명령어 입력

> `gcloud config set project [PROJECT_ID]`

> n1-standard-1 가상 머신을 두개 사용하기 위해서 아래 명령어를 입력한다.

> `gcloud container clusters create hello-world \
>                 --num-nodes 2 \
>                 --machine-type n1-standard-1 \
>                 --zone us-central1-a`

## pod 생성하기

pod는 관리와 네트워킹 목적으로 묶인 컨테이너들의 그룹이다. pod는 한 개 혹은 여러개의 컨테이너를 포함할 수 있다. `deployment` object는 pod를 생성하거나 확장할 때 사용하는 것이 권장된다. pod 생성할 떄는 kubectl 명령어를 이용한다.

> pod 생성을 위해 명령어 입력

> `kubectl run hello-node \
>     --image=gcr.io/[PROJECT_ID]/hello-node:v1 \
>     --port=8080`


## 외부 트래픽 허용하기
기본적으로 pod는 cluster 내부의 IP만 접근이 허용된다. 컨테이너를 Kubernetes 가상 네트워크 외부에서 접근할 수 있게 하려면 pod를 Kubernetes 서비스로서 노출시켜야 한다.

pod를 인터넷에 노출시키기 위해서 `kubectl expose` 명령어를 `--type="LoadBalancer"` flag와 함께 사용한다.
 `--type="LoadBalancer"`은 IP의 외부 접근을 가능하게 만들어 준다. 

`kubectl expose deployment hello-node --type="LoadBalancer"`

위의 명령어를 입력하면 pod가 직접적으로 노출되는 것이 아니라 `deployment`가 노출되는 것을 알아야한다.
Kubernetes master는 load balancer를 생성하고 Google Cloud Platform의 외부에서 접근할 수 있도록 방화벽 규칙, 타겟, Compute Engine 규칙을 생성한다. 즉, 이제 hello-node deployment는 외부에서 접근할 수 있게 되었다.

다음 명령어를 입력해서 서비스의 외부 접근이 가능한 IP 주소를 찾을 수 있다.

`kubectl get services`

> output

> NAME         CLUSTER-IP     EXTERNAL-IP      PORT(S)    AGE
> hello-node   10.3.250.149   104.154.90.147   8080/TCP   1m
> kubernetes   10.3.240.1     <none>           443/TCP    5m

위에서 `EXTERNAL-IP` 가 외부의 `load-balance IP`이다. `CLUSTER-IP`는 클라우드 가상 네트워크 내부에서만 사용하는 내부 IP이다.
이제 Google Cloud Platform이 아니라 직접 노트북의 브라우저에서 `http://[EXTERNAL-IP]:8000`을 입력하면 Hello Wolrd!가 출력된다.

위의 작업들을 통해서 우리는 몇가지 기능적들을 얻었다. 
* 우리는 우리의 작업이 실행되는 호스트를 명시할 필요가 없다.
* 우리는 서비스 모니터링과 재부팅에 대한 이점을 얻었다.

아래에서 Kubernetes 개발환경으로 어떤 이점을 얻을 수 있는지 더 알아봅시다.

## 서비스 확장하기

Kubernetes가 제공하는 강력한 기능 중 하나는 손쉽게 서비스를 확장하는 것이다.

아래 명령어로 `replication controller`에게 새로운 pod 복제품을 관리하라고 지시한다.
`kubectl scale deployment hello-node --replicas=4`

declarative approach는 여기서 사용된다. 새로운 인스턴스를 중단하거나 시작하는 것보다 몇 개의 인스턴스들이 항상 실행되될지 선언할 수 있다.

> `Kubernetes reconciliation loops`는 여러분이 요청한 것과 reality가 일치하는지 확인하고 필요하다면 실행한다. 
> // 이부분 잘 모르겠습니다..

아래 그림은 Kubernetes cluset의 상태를 나타낸 것이다.

![](https://gcpstaging-qwiklab-website-prod.s3.amazonaws.com/bundles/assets/c5c2b9abb999b060564be3dbcad7661745be76c671bcd5dd38810f0575f5dd7e.png)

## Roll out 

여러분이 deploy한 어플리케이션이 버그 픽스 혹은 기능 추가가 필요한 시점이 올 것이다.
Kubernetes는 여러분의 유저에 영향이 없게 유지하면서 새 버전을 deploy할 수 있게 도와준다.

> 이전에 작성한 server.js를 수정하고 다음 명령어를 실행한다.
> `docker build -t gcr.io/[PROJECT_ID]/hello-node:v2 .`
> `gcloud docker -- push gcr.io/[PROJECT_ID]/hello-node:v2`

Kubernetes는 여러분의 replicatioon controller를 자연스럽게 새로운 버전의 어플리케이션으로 업데이트 할 것이다.
실행중인 컨테이너의 이미지 라벨을 변경하기 위해서 여러분은 기존의 `hello-node deployment`를 편집할 것이다. 그리고 이미지의 태그를 v2로 변경할 것이다.

아래 명령어를 입력하면 `deployment yaml configuration` 전문을 보여준다.

 `kubectl edit deployment hello-node`

## 결론

> Kubernetes는 cluster를 생성할 수 있는데 cluster는 구글이 호스팅하는 Kubernetes master API server에 존재하고 worker nodes를 세팅한다. woker nodes는 가상 계산 엔진이다.
> kubernetes는 여러개의 container를 pod로 그룹화 시켜서 관리하고 네트워킹할 수 있다. (kubectl run 명령어를 통해서 deployment object가 생성된다.)
> Kubernetes를 통해서 docker의 이미지를 우리가 사용하는 인터넷에서 접근할 수 있도록 한다.
> 이미 구축한 deploy를 쉽게 확장할 수 있다.