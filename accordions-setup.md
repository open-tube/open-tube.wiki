1. master에 ansible 설치
```
$ yum install ansible –y

2. root로 로그인 가능 및 ssh key 생성 (여러 서버일때만) - 이미 설치전에 세팅 완료

3. accordion.tar.gz 압축풀기
```
$ tar xvfz accordion.tar.gz
$ cd accordion-installer

4. 환경 설정 - 1 (/etc/hosts 파일에 설치할 Master와 node들의 hostname과 ip주소를 등록합니다.) - 이미 설치전에 세팅완료
```
10.41.83.189 master
10.41.1.144 node001
10.41.4.147 node002

```
5. accordions 자체 hosts 파일 설정(여러대 서버 클러스터링)
```
acc-master   ansible_host=10.41.83.189   ansible_connection=local   node_role=infra
acc-node1    ansible_host=10.41.1.144   ansible_connection=ssh      ansible_user=root    node_role=infra
acc-node2    ansible_host=10.41.4.147    ansible_connection=ssh      ansible_user=root    node_role=infra

[master]
acc-master

[minions]
acc-node1
acc-node2

[all]
acc-master
acc-node1
acc-node2
```

5. group/all.yml 설정
