
<head>
<meta charset='UTF-8'><meta name='viewport' content='width=device-width initial-scale=1'>
</head>
<body><h1>Google Study Jam</h1>
<blockquote><p>우연한 기회로 Google Study Jam을 학교 선배님들과 참여하게 되었다. 이번 Google Study Jam에서는 Kubernetes, Docker, MongoDB, SlackBot을 배울 예정이다.</p>
</blockquote>
</ul>
<p>&nbsp;</p>
<h2>Chapter 0. Introduction to Docker </h2>
<p>&nbsp;</p>
<h3>개요 </h3>

<blockquote><p>쿠버네티스는 인기있는 컨테이너 조정 시스템이다. 쿠버네티스는 구글 클라우드 플랫폼의 통합을 염두에 두고 설계되었다. 이 퀘스트에서는 직접 실습을 통해서 도커 이미지와 컨테이너 설정, 완전한 쿠버네티스 엔진 어플리케이션 배치, 슬랙봇과 몽고디비를 쿠버네티스와 함께 통합할 것이다. 이 퀘스트는 너에게 컨테이너 통합 조정에 요구되는 현실적인 스킬을 가르쳐 줄 것이다.</p>
</blockquote>
<p>&nbsp;</p>
<h3>배울 것들</h3>
<hr />
<ul>
<li>Docker Container를 Run,Build,Debug 하기</li>

</ul>
<ul>
<li>Docker Hub와 Google Container Registry에서 Docker image를 Pull 하기</li>
<li>Google Container Registry에 Docker image를 Push 하기 `</li>

</ul>
<p>&nbsp;</p>
<h3>Build</h3>
<hr />
<ol>
<li> <code>Dockerfile</code> 생성하기</li>
<li> <code>node application</code> 생성하기</li>
<li> 이미지 빌드하기</li>
<li> 빌드한 이미지 run하기</li>

</ol>
<p>&nbsp;</p>
<h4>Dockerfile</h4>
<hr />
<blockquote><p>FROME node:6 / 기본이 되는 부모 이미지를 지정한다.. 이 경우에서는 Docker의 공식 이미지인 node 이미지 version 6를 사용한다.</p>
</blockquote>
<blockquote><p>WORKDIR /app / 컨테이너의 work directory를 지정한다.</p>
</blockquote>
<blockquote><p>ADD . /app 현재 디렉토리의 컨텐츠를 /app에 복사한다. &quot;.&quot; 을 입력하면 현재 디렉토리를 의미한다.</p>
</blockquote>
<blockquote><p>EXPOSE 80 / 컨테이너의 포트를 개방한다. TCP UDP를 지정할 수 있고 default는 TCP이다</p>
</blockquote>
<p>&nbsp;</p>
<h4>이미지 빌드하기</h4>
<hr />
<p><code>to docker build -t [image-name]:[tag]</code> 명령어를 입력해서 이미지를 빌드한다.</p>
<p>&nbsp;</p>
<h4>이미지 run하기</h4>
<hr />
<p><code>docker run -p [localhost_port]:[container_port] --name [container_name] [REPOSITORY]:[tag]</code> 명령어를 입력해서 빌드한 이미지를 run한다.</p>
<p>&nbsp;</p>
<h3>사용한 명령어들</h3>
<hr />
<blockquote><p><code>gcloud auth list</code> / gcloud에서 active된 account 리스트 보기 <br>
<code>gcloud config list project</code> / project ID 리스트를 확인하기<br>
<code>gcloud docker -- push gcr.io/[project-id]/REPOSITORY:tag</code><br>
<code>gcloud docker -- pull gcr.io/[project-id]/REPOSITORY:tag</code><br>
<code>dockeer run -p local port/container port -d gcr.io/[project-id]/REPOSITORY:tag</code><br>
<code>docker run *****</code> /  만약 local에 <strong>*</strong>에 해당하는 image가 없다면 docker hub라고 불리는 public registry에서 pull해온다.<br>
<code>docker images</code> / 이미지를 확인할 수 있다.<br>
<code>docker ps / running container</code> 리스트를 확인<br>
<code>docker ps -a / finished container</code> 까지 볼 수 있다. Container ID 등 metadata를 알아낼 수 있다. <br>
<code>doker run --name [container-name][IMAGE]</code>/ container name을 직접 정의하면서 이미지를 실행하기<br>
<code>docker run -p</code> / running container에서 port publish하기<br>
<code>docker build -t image-name:tag</code> / -t는 name:tag 문법으로 name과 tag를 정해준다.<br>
<code>curl [URL]</code> / URl에 해당하는 페이지를 연다.<br>
<code>docker exec -it [container_id] bash</code> 대화형 bash 세션을 컨테이너 안에서 실행한다. / -it은 컨테이너와 소통할 수 있게 한다.<br>
<code>docker run -i -t </code> /-i는 interactive의 약자로 사용자가 I/O 을 할 수 있게 만들어준다. -t는 가상 터미널 환경을 에물레이션 해준다.<br>
<code>docker inspect [container_id] --format</code> / Docker의 metadata를 조사할 수 있다.<br>
<code>docker stop $(docker ps -q)</code><br>
<code>docker rm $(docker ps -aq)</code><br>
<code>docker rmi [REPOSITOY] gcr.io/[project-id]/]REPOSITORY]:[tag]</code> / 이미지를 삭제한다.<br>
<code>docker rmi node:6</code> / node:6의 자식 이미지들을 삭제한다.<br>
<code>docker rmi $(docker images -aq)</code> / 남은 이미지들을 삭제한다.</p><br>
</blockquote>
<h3>결론</h3>
<hr />
<blockquote><p>docker를 이용해서 image를 push하고 image를 어디서나 사용할 수 있게 만든다. host에 docker가 설치되어 있는 동안, image는 application에 의존적이지않고 image를 기반으로 한 컨테이너를 실행할 수 있다.</p>
</blockquote>
<p>&nbsp;</p>
</body>
</html>