---
title: "[AWS] Lambda+API Gateway로 REST API 만들기 2026"
date: 2026-12-03 19:13:39 +0900
categories: ["DevOps", "AWS"]
tags: ["AWS", "Lambda", "람다", "API Gateway", "서버리스", "Serverless", "REST API", "AWS CLI", "AWS SAM", "따라하기"]
description: "AWS CLI로 Lambda와 API Gateway REST API를 만들어 curl로 호출하고 SAM으로 배포까지 자동화하는 따라하기. python3.14 런타임, REST·HTTP API 요금 비교, 자주 나는 오류 해결법을 2026년 기준으로 정리했습니다."
image: /assets/img/posts/aws-lambda-api-gateway-rest-api-cli/thumb.png
---

> **📌 이 글 요약**
> - **이 글로 할 수 있는 것**: AWS CLI만으로 Lambda 함수와 API Gateway REST API를 만들어 `curl`로 호출하고, 같은 구성을 AWS SAM으로 배포·삭제까지 자동화합니다.
> - **작성일**: 2026-12-03
> - **기준 환경·버전**: AWS CLI v2, AWS SAM CLI v1.174.1, Lambda 런타임 `python3.14` (모두 2026-12-03에 공식 문서·릴리즈 페이지에서 확인)
> - **이런 분께**: 콘솔 클릭 대신 복사해서 붙여넣을 수 있는 명령어로 서버리스 API를 처음 만들어 보려는 분

## 목차
1. 서버리스 REST API 구성 한눈에 보기
2. 실습 환경과 사전 준비
3. 진행 순서 미리보기
4. AWS CLI로 단계별 만들기 (1.1 ~ 1.7)
5. AWS SAM으로 배포 자동화하기 (2.1 ~ 2.5)
6. 최종 확인과 리소스 정리
7. 자주 나는 오류와 해결
8. 정리
9. 참고 자료

---

## 1. 서버리스 REST API 구성 한눈에 보기

서버를 직접 띄우지 않고 API를 만드는 가장 흔한 방법은 **API Gateway가 HTTP 요청을 받고, Lambda가 코드를 실행해 응답을 돌려주는** 구조입니다. 이 글에서는 API Gateway의 **REST API**에 **Lambda 프록시 통합(`AWS_PROXY`)**을 연결합니다. 프록시 통합을 쓰면 요청 정보(메서드, 경로, 쿼리 문자열 등)가 통째로 Lambda에 넘어가고, Lambda가 돌려준 상태 코드와 본문이 그대로 클라이언트에게 전달됩니다.

![Lambda와 API Gateway REST API로 만든 서버리스 API 전체 구성도](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img1.png)

> **💡 2026년에 바뀐 이름: Lambda Event Function**
> 2026년 6월 23일부터 AWS 문서는 기존 "Lambda 함수"를 **Lambda Event Function**이라고 부릅니다. 이름만 바뀐 것이라 기존 함수의 코드를 고치거나 다시 배포할 필요는 없습니다. CLI 명령어도 그대로 `aws lambda ...`를 씁니다. 같은 해 10월 12일에는 HTTP 서버를 그대로 실행하는 **Lambda Web Functions**가 새로 발표되었는데, 출시 시점에는 5개 리전에서만 제공되므로 이 글은 가장 널리 쓰이는 API Gateway + Lambda(Event Function) 구성으로 진행합니다.

### 왜 함수 URL이 아니라 API Gateway인가?

Lambda를 HTTP로 부르는 방법은 크게 두 가지입니다.

- **함수 URL**: URL 엔드포인트 자체에는 추가 요금이 없고 설정이 간단합니다. 인증은 IAM 또는 공개(인증 없음)만 고를 수 있어 간단한 앱이나 프로토타입에 어울립니다.
- **API Gateway**: Lambda 권한 부여자, Cognito, OAuth 같은 다양한 인증 방식과 스로틀링·캐싱 기능을 제공합니다. 규모가 크거나 고급 기능이 필요한 운영 환경에 AWS가 권하는 방식입니다.

### REST API와 HTTP API, 무엇을 고를까?

API Gateway 안에서도 **REST API**와 **HTTP API** 두 종류가 있습니다. REST API는 기능이 많고, HTTP API는 기능을 덜어낸 대신 더 저렴합니다. AWS WAF 연동, 캐싱 같은 기능이 필요하면 REST API를 골라야 합니다. 2026년 11월 17일부터는 REST API에서도 JWT 권한 부여자를 쓸 수 있게 되어 둘 사이의 인증 기능 차이가 줄었습니다.

![API Gateway REST API와 HTTP API 기능·요금 비교 표](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img4.png)

요청 100만 건당 요금만 놓고 보면 차이가 꽤 큽니다. 아래 수치는 각 공식 요금 페이지의 계산 예시에 나온 첫 구간 요금입니다(REST API는 월 첫 3억 3,300만 건, HTTP API는 첫 3억 건 기준).

![API Gateway REST API, HTTP API, Lambda 요청 100만 건당 요금 비교 차트](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img5.png)

이 글은 기능이 가장 많고 공식 튜토리얼도 풍부한 **REST API**로 진행합니다. 비용이 가장 중요하고 WAF·캐싱이 필요 없다면 HTTP API도 검토해 보세요.

---

## 2. 실습 환경과 사전 준비

| 항목 | 내용 |
|---|---|
| OS | macOS 또는 Linux (Windows는 WSL 권장) |
| AWS 계정 | 필요. IAM 역할·Lambda·API Gateway를 만들 수 있는 권한 |
| AWS CLI | v2, `aws configure`로 자격 증명과 리전 설정 완료 |
| AWS SAM CLI | v1.174.1 (5장 SAM 실습에만 필요) |
| Lambda 런타임 | `python3.14` (Amazon Linux 2023 기반) |
| Docker | 선택. `sam local`로 로컬 테스트할 때만 필요 |
| 기타 | `zip`, `curl` 명령 |

**런타임 버전 주의**
- 인터넷의 예전 예제에는 `python3.11`(Amazon Linux 2 기반)이나 `python3.9`가 자주 나옵니다. Amazon Linux 2는 **2026년 6월 30일에 지원이 끝났기** 때문에 새로 만드는 함수는 Amazon Linux 2023 기반 런타임을 쓰는 것이 좋습니다.
- 이 글은 `python3.14`(지원 종료 예정 2029-06-30)를 씁니다. Node.js를 쓴다면 `nodejs24.x`(지원 종료 예정 2028-04-30)가 무난합니다.
- Node.js 26·Python 3.15 런타임은 2026년 8월에 **프리뷰**로 문서에 추가되었고, SAM CLI도 v1.173.0부터 지원합니다. 다만 정식 출시 시점은 아직 확인되지 않으니 실습용으로는 위 버전을 권합니다.
- 지원 중인 모든 런타임은 x86_64와 arm64를 둘 다 지원합니다.

![AWS Lambda 지원 런타임 목록에서 python3.14 지원 종료 예정일을 확인하는 화면](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img7.png)

**요금 걱정은?**
- Lambda는 매월 요청 100만 건과 40만 GB-초까지 무료입니다.
- API Gateway는 신규 고객에게 최대 12개월 동안 매월 REST API 호출 100만 건을 무료로 줍니다. 단, 요금 페이지에 2025년 7월 15일부터 적용되는 신규 고객 프리 티어 크레딧 안내가 따로 있어 계정 생성일에 따라 조건이 다를 수 있습니다. 본인 계정의 프리 티어 조건을 꼭 확인하세요.
- 실습이 끝나면 6장의 정리 명령으로 리소스를 반드시 지웁니다.

---

## 3. 진행 순서 미리보기

1. 작업용 변수 설정
2. Lambda 실행 역할(IAM Role) 만들기
3. Lambda 함수 코드 작성·패키징·생성
4. REST API와 리소스(`/helloworld`) 만들기
5. `ANY` 메서드와 Lambda 프록시 통합 연결
6. API Gateway에 Lambda 호출 권한 주기
7. `test` 스테이지로 배포하고 `curl`로 호출
8. (자동화) 같은 구성을 AWS SAM으로 배포
9. 리소스 정리

![AWS CLI로 Lambda와 API Gateway REST API를 만드는 진행 순서 흐름도](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img2.png)

---

## 4. AWS CLI로 단계별 만들기

> 아래 명령은 **같은 터미널 창**에서 이어서 실행해야 합니다. 앞에서 만든 변수(`$API_ID` 등)를 뒤에서 계속 쓰기 때문입니다. 실습용 폴더를 하나 만들고 그 안에서 진행하세요.

```bash
mkdir lambda-api-demo && cd lambda-api-demo
```

### 1.1 작업용 변수 설정

```bash
export REGION="ap-northeast-2"
export AWS_DEFAULT_REGION="$REGION"
export FUNCTION_NAME="hello-api-fn"
export ROLE_NAME="hello-api-fn-role"
export API_NAME="hello-api"
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "$ACCOUNT_ID / $REGION"
```

리전은 서울(`ap-northeast-2`)로 두었습니다. 다른 리전을 쓰려면 첫 줄만 바꾸면 됩니다. 마지막 줄에서 12자리 계정 ID와 리전이 출력되면 CLI 설정이 정상입니다.

### 1.2 Lambda 실행 역할(IAM Role) 만들기

Lambda가 실행될 때 사용할 역할입니다. Lambda 서비스가 이 역할을 맡을 수 있도록 신뢰 정책을 만들고, 기본 실행 권한 정책을 붙입니다.

```bash
cat > trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
```

```bash
aws iam create-role \
  --role-name "$ROLE_NAME" \
  --assume-role-policy-document file://trust-policy.json
```

```bash
aws iam attach-role-policy \
  --role-name "$ROLE_NAME" \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

`create-role`이 성공하면 역할 정보가 JSON으로 출력되고, `attach-role-policy`는 성공해도 아무것도 출력하지 않습니다.

### 1.3 Lambda 함수 코드 작성과 생성

프록시 통합에서는 Lambda가 `statusCode`, `headers`, `body`를 가진 객체를 돌려줘야 합니다. 쿼리 문자열의 `name` 값을 받아 인사말을 돌려주는 간단한 함수를 만듭니다.

```bash
cat > lambda_function.py << 'EOF'
import json

def lambda_handler(event, context):
    params = event.get("queryStringParameters") or {}
    name = params.get("name", "World")
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({
            "message": f"Hello, {name}!",
            "method": event.get("httpMethod"),
            "path": event.get("path"),
        }, ensure_ascii=False),
    }
EOF
```

```bash
zip function.zip lambda_function.py
```

```bash
sleep 10
aws lambda create-function \
  --function-name "$FUNCTION_NAME" \
  --runtime python3.14 \
  --role "arn:aws:iam::$ACCOUNT_ID:role/$ROLE_NAME" \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --timeout 30 \
  --memory-size 128
```

- `sleep 10`은 방금 만든 역할을 쓰기 전에 잠깐 기다리는 용도입니다.
- 공식 CLI 예제는 `python3.11`을 쓰지만, 앞에서 설명한 이유로 `python3.14`로 바꿨습니다.
- 타임아웃 30초, 메모리 128MB는 공식 예제와 같은 값입니다. 메모리는 128MB~10,240MB 사이에서 1MB 단위로 정할 수 있고, 1,769MB일 때 vCPU 1개만큼의 성능을 받습니다.

성공하면 `"FunctionName": "hello-api-fn"`, `"Runtime": "python3.14"`가 들어 있는 JSON이 출력됩니다.

### 1.4 REST API와 리소스 만들기

```bash
export API_ID=$(aws apigateway create-rest-api \
  --name "$API_NAME" \
  --endpoint-configuration types=REGIONAL \
  --query id --output text)
echo "API_ID=$API_ID"
```

```bash
export ROOT_RESOURCE_ID=$(aws apigateway get-resources \
  --rest-api-id "$API_ID" \
  --query 'items[?path==`/`].id' --output text)
echo "ROOT_RESOURCE_ID=$ROOT_RESOURCE_ID"
```

```bash
export RESOURCE_ID=$(aws apigateway create-resource \
  --rest-api-id "$API_ID" \
  --parent-id "$ROOT_RESOURCE_ID" \
  --path-part helloworld \
  --query id --output text)
echo "RESOURCE_ID=$RESOURCE_ID"
```

엔드포인트 유형은 `REGIONAL`로 만들었습니다. 각 `echo`에서 영문·숫자로 된 ID가 출력되면 다음 단계로 넘어갑니다.

### 1.5 ANY 메서드와 Lambda 프록시 통합 연결

```bash
aws apigateway put-method \
  --rest-api-id "$API_ID" \
  --resource-id "$RESOURCE_ID" \
  --http-method ANY \
  --authorization-type NONE
```

```bash
aws apigateway put-integration \
  --rest-api-id "$API_ID" \
  --resource-id "$RESOURCE_ID" \
  --http-method ANY \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri "arn:aws:apigateway:$REGION:lambda:path/2015-03-31/functions/arn:aws:lambda:$REGION:$ACCOUNT_ID:function:$FUNCTION_NAME/invocations"
```

- `ANY`는 GET, POST 등 모든 HTTP 메서드를 하나로 받는다는 뜻입니다.
- `--integration-http-method POST`는 **클라이언트가 보내는 메서드와 상관없이** API Gateway가 Lambda를 호출할 때 쓰는 방식이라 `POST`로 둡니다.
- ⚠️ `--authorization-type NONE`은 **인증 없이 누구나 호출할 수 있는 공개 API**라는 뜻입니다. 공식 예제도 학습용으로 일부러 이렇게 만들었고, 운영 환경용이 아니라고 밝히고 있습니다. 실습이 끝나면 꼭 삭제하세요.

### 1.6 API Gateway에 Lambda 호출 권한 주기

API Gateway가 이 함수를 실행해도 된다는 허락을 Lambda 쪽에 등록합니다. 이 단계를 빠뜨리면 API는 만들어져도 Lambda를 부르지 못합니다.

```bash
aws lambda add-permission \
  --function-name "$FUNCTION_NAME" \
  --statement-id apigateway-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$ACCOUNT_ID:$API_ID/*/*"
```

### 1.7 test 스테이지로 배포하고 호출하기

API를 만들기만 해서는 외부에서 호출할 수 없습니다. **배포(deployment)와 스테이지(stage)**를 만들어야 클라이언트가 부를 수 있는 주소가 생깁니다. 공식 튜토리얼처럼 스테이지 이름은 `test`로 합니다.

```bash
aws apigateway create-deployment \
  --rest-api-id "$API_ID" \
  --stage-name test
```

```bash
export INVOKE_URL="https://$API_ID.execute-api.$REGION.amazonaws.com/test/helloworld"
echo "$INVOKE_URL"
```

```bash
curl "$INVOKE_URL?name=BlogMotion"
```

정상이라면 위에서 만든 함수 코드에 따라 다음과 같이 출력됩니다.

```json
{"message": "Hello, BlogMotion!", "method": "GET", "path": "/helloworld"}
```

같은 주소로 POST도 보내 보세요. `ANY` 메서드라 같은 함수가 처리합니다.

```bash
curl -X POST "$INVOKE_URL" -H "Content-Type: application/json" -d '{"hello": "world"}'
```

```json
{"message": "Hello, World!", "method": "POST", "path": "/helloworld"}
```

요청 하나가 처리되는 흐름을 그림으로 보면 다음과 같습니다.

![curl 요청이 API Gateway test 스테이지를 거쳐 Lambda 프록시 통합으로 처리되는 시퀀스 다이어그램](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img3.png)

> **참고**: 이 과정을 한 번에 실행하는 공식 셸 스크립트가 AWS Samples GitHub(`087-apigateway-lambda-integration`)에 있습니다. 스크립트는 끝나면 만든 리소스를 자동으로 지웁니다.

---

## 5. AWS SAM으로 배포 자동화하기

CLI로 하나씩 만들어 보면 구조를 이해하기 좋지만, 매번 이렇게 하기는 번거롭습니다. **AWS SAM**을 쓰면 API Gateway, Lambda, IAM 역할로 이루어진 구성을 CloudFormation 스택으로 한 번에 배포하고 지울 수 있습니다.

### 2.1 SAM CLI 버전 확인

```bash
sam --version
```

2026-12-03 기준 최신 안정 버전은 **v1.174.1**입니다. 버전이 낮다면 먼저 업데이트하세요.

### 2.2 프로젝트 만들기

```bash
sam init
```

대화형 질문에서 **AWS Quick Start Templates → Hello World Example**을 고르고, 런타임은 `python3.14`를 선택합니다. 프로젝트 이름을 `sam-app`으로 정했다면 그 폴더로 이동합니다.

```bash
cd sam-app
```

> 공식 SAM 튜토리얼의 예시 출력은 `python3.9` 기준이라 오래되었습니다. 예시와 화면이 조금 달라도 런타임은 현재 지원되는 최신 버전을 고르세요.

### 2.3 빌드와 배포

```bash
sam build
```

```bash
sam deploy --guided
```

`--guided`를 붙이면 스택 이름, 리전 같은 배포 설정을 대화형으로 물어봅니다. 배포가 끝나면 API 주소를 확인합니다.

```bash
sam list endpoints --output json
```

출력된 API 주소의 `/hello` 경로를 `curl`로 호출하면 Hello World 응답을 받을 수 있습니다.

### 2.4 로컬에서 테스트하기 (Docker 필요)

```bash
sam local start-api
```

이 단계는 **내 컴퓨터에 Docker가 있어야** 합니다. 실행되면 `http://127.0.0.1:3000/hello`에 API가 뜹니다. 다른 터미널 창에서 호출해 봅니다.

```bash
curl http://127.0.0.1:3000/hello
```

코드를 고칠 때마다 클라우드에 바로 반영하고 싶다면 `sam sync --watch`를 쓸 수 있지만, AWS는 이 기능을 **개발용 환경에서만** 쓰라고 권합니다.

### 2.5 SAM 스택 삭제

```bash
sam delete
```

스택과 함께 배포에 쓰인 S3 산출물까지 지웁니다.

---

## 6. 최종 확인과 리소스 정리

### 최종 확인

CLI로 만든 API를 API Gateway 안에서 직접 테스트할 수도 있습니다.

```bash
aws apigateway test-invoke-method \
  --rest-api-id "$API_ID" \
  --resource-id "$RESOURCE_ID" \
  --http-method GET \
  --path-with-query-string '/helloworld?name=test' \
  --query '[status, body]'
```

`200`과 `Hello, test!`가 들어 있는 본문이 나오면 API Gateway → Lambda 연결이 정상입니다.

### 리소스 정리 (4장 CLI 실습분)

공개 API를 그대로 두지 않도록 실습이 끝나면 바로 지웁니다.

```bash
aws apigateway delete-rest-api --rest-api-id "$API_ID"
```

```bash
aws lambda delete-function --function-name "$FUNCTION_NAME"
```

```bash
aws iam detach-role-policy \
  --role-name "$ROLE_NAME" \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

```bash
aws iam delete-role --role-name "$ROLE_NAME"
```

### 운영 환경으로 가기 전에 할 일

학습용 예제는 인증, 입력 검증, 스로틀링이 없습니다. 실제 서비스에 쓰려면 최소한 다음을 챙기세요.

- **인증 추가**: 2026년 11월 17일부터 REST API에서도 JWT 권한 부여자를 지원하므로, OIDC 공급자가 발급한 토큰 검증을 붙일 수 있습니다.
- **함수 분리**: 공식 튜토리얼은 메서드 하나로 모든 작업을 처리하는 방식은 데모용이라고 설명합니다. 실제로는 작업마다 함수와 메서드를 나누는 편이 좋습니다.
- **리소스 수 관리**: REST API는 API당 리소스가 기본 300개, 스테이지가 기본 10개까지입니다. 경로가 많다면 `{proxy+}` 경로로 묶는 방법을 고려하세요.

---

## 7. 자주 나는 오류와 해결

먼저 자주 부딪히는 기본 한도를 표로 정리했습니다.

![Lambda와 API Gateway REST API에서 꼭 알아야 할 기본 한도(할당량) 표](/assets/img/posts/aws-lambda-api-gateway-rest-api-cli/img6.png)

| 증상 | 원인 | 해결 |
|---|---|---|
| API를 만들었는데 호출할 주소가 없음 | 배포·스테이지를 만들지 않음 | 1.7의 `create-deployment --stage-name test` 실행 |
| API는 있는데 Lambda를 부르지 못함 | API Gateway의 Lambda 호출 권한 누락 | 1.6의 `add-permission` 실행, `--source-arn`의 리전·계정·API ID 확인 |
| Lambda는 오래 돌 수 있다는데 API 응답이 29초쯤에서 끊김 | REST API 통합 타임아웃(50ms~29초) | Lambda 최대 실행 시간은 30분(1,800초)이지만 API로 부를 땐 29초가 사실상 한계. 긴 작업은 따로 분리. Regional·Private API는 계정 스로틀 할당량이 줄어드는 대신 29초 이상으로 늘릴 수 있음 |
| 큰 요청·응답이 실패 | 페이로드 한도 | Lambda 동기 호출은 요청·응답 각 6MB, REST API는 10MB까지 |
| 트래픽이 몰리면 일부 요청 실패 | API Gateway 기본 처리량(초당 10,000, 버스트 5,000)이 Lambda 기본 동시 실행 한도(리전당 1,000)보다 큼 | 동시 실행 할당량 증가 요청 또는 API 스로틀링 설정. 신규 계정은 더 낮은 동시 실행 한도로 시작할 수 있음 |
| 예전 블로그 예제를 그대로 따라 함 | `python3.11`(Amazon Linux 2 기반), `python3.9` 같은 오래된 런타임 | `python3.14`, `nodejs24.x` 같은 Amazon Linux 2023 기반 런타임 사용 |
| `sam local start-api`가 실행되지 않음 | Docker 없음 | Docker를 설치·실행한 뒤 다시 시도 |
| 배포 패키지 업로드 실패 | zip 크기 초과 | zip 배포는 압축 50MB, 압축 해제 250MB까지 |

---

## 8. 정리

- **API Gateway REST API + Lambda 프록시 통합**은 서버 없이 HTTP API를 만드는 가장 기본적인 조합입니다.
- CLI 흐름은 **역할 → 함수 → REST API·리소스 → 메서드·통합 → 호출 권한 → 배포** 순서만 기억하면 됩니다.
- 반복 배포는 **AWS SAM**(`sam build` → `sam deploy`)으로 자동화하고, 끝나면 `sam delete`로 정리합니다.
- 2026년 기준으로 기존 Lambda 함수의 공식 명칭은 **Lambda Event Function**이고, 새로 만들 땐 **Amazon Linux 2023 기반 런타임**(`python3.14` 등)을 쓰세요.
- API로 호출할 때 실질 시간 한계는 Lambda의 30분이 아니라 **REST API 통합 타임아웃 29초**입니다.
- 실습용 API는 인증이 없으니 **꼭 삭제**하고, 운영 전에는 JWT 권한 부여자 같은 인증을 붙이세요.

---

## 참고 자료

- [Tutorial: Using Lambda with API Gateway — AWS Lambda 개발자 가이드](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway-tutorial.html)
- [Choose between REST APIs and HTTP APIs — Amazon API Gateway 개발자 가이드](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Select a method to invoke your Lambda Event Function using an HTTP request — AWS Lambda 개발자 가이드](https://docs.aws.amazon.com/lambda/latest/dg/apig-http-invoke-decision.html)
- [API Gateway examples using AWS CLI with Bash script — AWS CLI 사용자 가이드](https://docs.aws.amazon.com/cli/latest/userguide/bash_api-gateway_code_examples.html)
- [Lambda quotas — AWS Lambda 개발자 가이드](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Quotas for configuring and running a REST API in API Gateway — Amazon API Gateway 개발자 가이드](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html)
- [Tutorial: Deploy a Hello World application with AWS SAM — AWS SAM 개발자 가이드](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started-hello-world.html)
- [Lambda Event Function runtimes — AWS Lambda 개발자 가이드](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [AWS Lambda Developer Guide - Document history](https://docs.aws.amazon.com/lambda/latest/dg/lambda-releases.html)
- [Amazon API Gateway Developer Guide - Document history](https://docs.aws.amazon.com/apigateway/latest/developerguide/history.html)
- [AWS Lambda announces Lambda Web Functions — AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/)
- [aws/aws-sam-cli Releases — GitHub](https://github.com/aws/aws-sam-cli/releases)
- [sample-developer-tutorials: 087-apigateway-lambda-integration — AWS Samples GitHub](https://github.com/aws-samples/sample-developer-tutorials/tree/main/tuts/087-apigateway-lambda-integration)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
