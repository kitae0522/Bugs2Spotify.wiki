# How to start

## Step1. Clone The Repo
이 프로젝트 Repository를 아래 명령어를 활용하여 Clone하세요.

```shell
git clone https://github.com/kitae0522/Bugs2Spotify.git
```

## Step2. Get Spotify API token
이 프로젝트를 실행하기 위해선 스포티파이API 토큰이 필요합니다. 스포티파이 로그인을 한 후, [여기](https://developer.spotify.com/dashboard/create)서 아래와 같이 작성 후, Save 버튼을 눌러주세요.

![1](https://github.com/kitae0522/Bugs2Spotify/assets/40349572/206507ab-e375-4621-88c7-259662e8f53e)

Settings로 들어가, `Client ID`와 `Client Secret`을 확인해주세요.
![2](https://github.com/kitae0522/Bugs2Spotify/assets/40349572/a07169c4-23f8-4563-858f-d84180e5bd17)

## Step3. Edit The `config.json` File
`config-example.json` 파일을 `config.json` 파일로 이름을 변경하고, 안에 내용을 수정하세요.

```json
{
  "client_id": "step2에서 얻어낸 client_id",
  "client_secret": "step2에서 얻어낸 client_secret",
  "redirect_uri": "step2에서 설정한 redirect_uri"
}
```

## Step4. Run Program
아래 명령어를 입력하여, 프로그램을 시작합니다.

```shell
python3 run.py
```