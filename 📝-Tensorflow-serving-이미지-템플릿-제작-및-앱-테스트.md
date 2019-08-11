### 앱 설치 확인
![image](https://user-images.githubusercontent.com/12870549/62830553-e7db7880-bc4b-11e9-8f8d-cabe9331baab.png)

### 모델 배포
1. 모든 모델파일은 아코디언 마스터 서버의 /models/${MODEL_NAME} 과 같은 형태로 배포하면 됩니다.
2. 모델파일 저장 이후, 아코디언 볼륨에서 hostpath로 등록합니다.
3. tensorflow/serving 템플릿을 선택한 후 노드포트로 설정합니다.

![image](https://user-images.githubusercontent.com/12870549/62830608-810a8f00-bc4c-11e9-9e37-ca8a5f198d4c.png)

4. storage형태로 배포하며, 환경변수 MODEL_NAME=${MODEL_NAME} 등록합니다.
5. 아까만든 볼륨을 /models/${MODEL_NAME} 에 마운트합니다. (텐서플로 서빙 기본 모델 경로)
4. (선택)http://0.0.0.0:${NODEPORT}/v1/models/${MODEL_NAME} 를 통해 healthcheck를 할 수 있습니다.

### 수동으로 healthcheck 결과
![image](https://user-images.githubusercontent.com/12870549/62830618-a4353e80-bc4c-11e9-812e-e2802f243ae3.png)

### TODOS
- [ ] GPU사용시 메모리 제한
- [ ] 텐서서빙 모델의 버전관리