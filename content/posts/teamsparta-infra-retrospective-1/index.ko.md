---
title: "팀스파르타 테라폼 도입기 - 일관성 있는 인프라를 위해"
date: 2026-11-10
draft: false
tone: "polite"
tags:
  ["terraform", "iac", "aws-ecs", "github-actions", "ci-cd", "retrospective"]
translationKey: "teamsparta-infra-retrospective-1"
summary: "팀스파르타에서 테라폼을 도입하게 된 계기와 기존에 운영하고 있던 ECS 서비스들을 이관하면서 작업 정의와 배포 방식을 어떻게 관리할지 고민했던 내용들을 정리하였습니다."
---

## 1. 처음 마주한 인프라

![얽히고설킨 보안 그룹과 서버들 앞에서 고민하는 모습](images/tangled-security-groups.png)

안녕하세요. 팀스파르타 플랫폼개발팀 인프라파트에서 데브옵스 엔지니어로 일하고 있는 강형준입니다.

저는 원래 팀스파르타에서 백엔드 개발을 하다가 올해 4월부터 인프라파트에서 일을 하게 되었습니다. 제가 합류했을 당시 인프라파트는 저를 포함하여 QA 엔지니어, 데이터 엔지니어로 구성되어 있었고, 저는 AWS에 구축되어 있던 인프라를 정리하는 일을 맡게 되었습니다.

인프라를 정리한다고 하면 굉장히 막연한데요. 예를 들어 새로운 백엔드 서비스를 하나 만들어야 한다고 하면, 앞으로 ECS 서비스는 어떤 식으로 구성할지, 데이터베이스가 필요한 경우에는 어떻게 구축해 드릴지와 같은 것들을 하나씩 정해 나가는 일이었습니다.

![6월부터 11월까지 리소스별로 누적한 테라폼 관리 leaf 수 추이 - 7~8월 dev·test ECS 서비스를 import하며 급증해 11월에 231개가 되었다](images/terraform-leaf-growth.png)

위 그래프는 6월에 본격적으로 테라폼을 사용하기 시작하면서부터 글을 작성하고 있는 11월까지 테라폼으로 관리하게 된 리소스들을 leaf 단위로 나타낸 것입니다. leaf에 대해서는 아래에서 좀 더 자세하게 설명드리겠지만, 우선 하나의 서비스를 dev, test, stage, prod 환경에 각각 구축하는 경우 ECS 쪽에 4개의 leaf가 생긴다고 보시면 됩니다. 현재는 ECS, Lambda, EC2 등을 포함하여 총 231개의 leaf를 관리하고 있습니다.

이번 글에서는 이 중 가장 많은 시간을 할애했던 ECS 서비스 이관 작업과, 이 과정에서 GitHub Actions를 통해 배포하는 방식을 통일하게 된 계기에 대해서 작성해 보려고 합니다.

### 1.1 콘솔에서 만들어진 리소스들

기존에 어떤 식으로 서비스를 구축하고 있었는지 확인하기 위해서 AWS 콘솔에 들어가 보면, 같은 ECS를 사용하고 있더라도 서비스마다 구성이 조금씩 달랐습니다. 대부분 콘솔에서 직접 만들어진 리소스들이었기 때문에 현재 어떤 설정이 되어 있는지는 확인할 수 있었지만, 언제 어떤 이유로 설정을 변경했는지까지 파악하기는 어려웠습니다.

예를 들어 ECS에서 실행하고 있는 태스크 수를 2개에서 3개로 늘린다고 가정해 보겠습니다. 콘솔에서 해당 서비스를 찾아 원하는 태스크 수를 3개로 변경해 주면 됩니다. 사실 이 작업 하나만 놓고 보면 테라폼을 설치하고 코드를 작성하는 것보다 콘솔에서 직접 수정하는 것이 훨씬 간단합니다.

테라폼을 사용하는 경우에는 코드에 `desired_count = 3`이라고 작성해 둡니다. 테라폼은 기존 설정값이 2개라면 3개로 변경해 주고, 이미 3개로 설정되어 있다면 별다른 작업을 하지 않습니다. 이렇게 최종적으로 어떤 상태가 되었으면 좋겠는지를 명시해 두는 방식을 **선언형**(Declarative)이라고 합니다. 뒤에서 다시 말씀드리겠지만, 오토스케일링을 사용하는 경우에는 오히려 테라폼이 매번 이 값을 3으로 맞춰 주면 곤란해집니다.

![ClickOps와 GitOps 비교](images/clickops-vs-gitops.png)

_출처: [devopsschool.com](https://www.devopsschool.com/blog/how-to-implement-gitops-using-terraform/)_

개인적으로 예전부터 GitOps에 관심이 많았습니다. 위의 예시에서 제가 왜 태스크를 하나 더 띄우려고 하는지 PR에 작성해 두면, 같이 작업하는 팀원분들도 변경되는 내용을 확인하고 의견을 주실 수 있습니다. 애플리케이션을 개발하면서 굉장히 당연하게 하고 있던 코드 리뷰를 인프라를 변경할 때도 똑같이 할 수 있다는 점이 좋았습니다.

또한 당시 코딩 에이전트를 사용하면서 테라폼으로 AWS 인프라를 관리하고 있으면 에이전트의 도움을 받을 수 있는 부분이 굉장히 많겠다는 생각을 했습니다. 새로운 서비스를 하나 만들어 달라고 할 때도 기존에 만들어 둔 서비스의 코드를 같이 참고할 수 있기 때문입니다.

### 1.2 테라폼의 도입과 데브옵스의 고민

![테라폼 설계도 한 장으로 여러 서비스를 프로비저닝하는 모습](images/terraform-provisioning.png)

제가 인프라파트에 합류하기 이전에도 일부 서비스는 테라폼으로 프로비저닝하고 있었고, 내부적으로 테라폼 도입에 대한 논의도 있었기 때문에 도입 자체는 어렵지 않았습니다. 우선 저에게 처음으로 들어온 서비스 프로비저닝 요청부터 테라폼을 통해서 작업하였습니다.

처음에는 제가 테라폼과 AI 에이전트를 잘 활용해서 팀원분들이 요청해 주시는 것들을 빠르게 처리해 드리면 되겠다는 생각이었습니다. 실제로 3계층(3-tier) 구조의 애플리케이션을 하나 구축하는 데 반나절 정도 걸리던 것을 한 시간 이내에 작업할 수 있게 되었습니다.

그런데 저만 AI 에이전트를 사용하는 것이 아니다 보니 개발자분들이 서비스를 개발하시는 속도도 굉장히 빨라졌습니다. 제 나름대로는 이전보다 작업하는 속도가 많이 빨라졌다고 생각했는데 여전히 할 일이 많았습니다.

개인적으로 데브옵스에서 중요하게 생각하는 부분 중 하나가 개발과 운영 사이의 벽을 허무는 일입니다. 기왕 테라폼으로 작업한 내용들을 하나의 GitHub 레포지토리에서 관리하고 있으니, 개발자분들도 기존에 제가 작업해 둔 내용을 참고해서 직접 필요한 인프라를 프로비저닝하실 수 있도록 하면 좋겠다는 생각을 하게 되었습니다.

---

## 2. 테라폼으로 ECS 들여오기

![non-prod와 prod 계정, 환경별 칸에 leaf를 정리하는 모습](images/leaf-by-account-env.png)

여러 팀원분들이 하나의 레포지토리에서 작업을 하게 된다면, 우선 본인이 담당하고 있는 서비스가 어디에 있는지 쉽게 찾을 수 있어야 했습니다. 또한 test 환경에 있는 서비스를 수정하다가 실수로 prod 환경에까지 영향을 주는 일은 없었으면 했습니다.

### 2.1 계정과 환경으로 나눈 leaf 구조

레포의 디렉터리는 `<리소스>/<서비스명>/<환경>_<리전>/` 세 단계로 나뉩니다. 가장 안쪽 디렉터리를 **leaf**라고 부르는데요, leaf 하나가 곧 하나의 테라폼 루트 모듈이자 하나의 state 파일입니다.

```text
terraform/
├── modules/
│   └── ecs_app_service/            # ECS 서비스 공용 모듈
├── variables/
│   └── var_global.tf               # 모든 leaf가 심볼릭 링크로 공유
├── ecs/
│   ├── example-backend/
│   │   ├── dev_apnortheast2/       # leaf (non-prod 계정)
│   │   ├── test_apnortheast2/      # leaf (non-prod 계정)
│   │   ├── stage_apnortheast2/     # leaf (non-prod 계정)
│   │   └── prod_apnortheast2/      # leaf (prod 계정)
│   ├── dev-shared/                 # dev 공용 클러스터·ALB
│   ├── test-shared/                # test 공용 클러스터·ALB·리스너·IAM role
│   ├── stage-shared/               # stage 공용 클러스터·ALB·리스너·IAM role
│   └── clusters/                   # prod ECS 클러스터 모음
├── rds/
├── elasticache/
├── s3/
│   └── ecs-taskdefs/               # task definition 정본 저장소 (2.4)
└── ...
```

환경이 곧 계정을 결정합니다. 팀스파르타는 prod, non-prod, sandbox 세 개의 계정을 사용하는데요. 처음에는 하나의 AWS 계정에 모든 환경이 섞여 있었지만, 지금은 prod만 prod 계정에 두고 dev·test·stage는 모두 non-prod 계정으로 옮겼습니다. 계정이 다르면 state 버킷도 다르기 때문에 **계정 경계가 곧 state 경계**가 됩니다. 그래서 leaf의 `backend.tf`만 보면 이 leaf가 어느 계정에 속하는지 알 수 있습니다.

```hcl
# ecs/example-backend/prod_apnortheast2/backend.tf
terraform {
  backend "s3" {
    bucket         = "<prod-account>-apnortheast2-tfstate"
    key            = "provisioning/terraform/ecs/example-backend/prod_apnortheast2/terraform.tfstate"
    region         = "ap-northeast-2"
    encrypt        = true
    dynamodb_table = "terraform-lock"
  }
}
```

ECS 클러스터는 계정마다 쓰는 방식이 다릅니다. non-prod 계정의 dev·test·stage는 환경마다 클러스터를 하나씩만 두고, 그 환경의 모든 서비스를 한 클러스터에 함께 올립니다. 그래서 환경마다 `dev-shared`, `test-shared`, `stage-shared`라는 공용 leaf가 있는데요. 이 leaf가 공용 ECS 클러스터와 공용 ALB, HTTPS 리스너, ALB 보안 그룹, 서비스들이 함께 쓰는 IAM role(실행·태스크·배포용)을 소유합니다. 서비스 leaf는 `terraform_remote_state`로 공용 leaf의 출력값(클러스터 ID, 리스너 ARN, IAM role ARN)을 읽어 와서, 자기 몫인 타깃 그룹과 호스트 기반 리스너 룰만 만듭니다. 서비스가 늘어나도 공용 leaf는 바뀌지 않고, 공용 리소스를 서비스 leaf에서 다시 선언하는 일도 없습니다. 소유자를 한 곳으로 정해 둔 것입니다.

![non-prod 계정은 환경마다 공용 leaf가 소유한 클러스터를 서비스 leaf가 terraform_remote_state로 읽어 쓰고, prod 계정은 clusters leaf가 소유한 서비스별 클러스터와 전용 ALB를 쓰는 구조](images/leaf-structure.png)

반면 prod는 웬만하면 서비스마다 클러스터와 ALB를 따로 둡니다. prod 클러스터는 `ecs/clusters` leaf 하나가 모아서 소유하고, 서비스 leaf는 클러스터 이름으로 `data` 소스를 조회해 그 위에 서비스를 올린 뒤, 서비스 전용 ALB의 443 리스너에 호스트 룰만 붙입니다. 이 글을 쓰는 시점에 non-prod의 공용 클러스터 3개에는 환경별로 17~24개의 서비스가 올라가 있고, prod에는 17개의 클러스터가 있습니다.

### 2.2 왜 leaf 단위로 쪼갰을까

사실 처음에는 이렇게까지 디렉터리를 나누어서 관리할 생각은 없었습니다. 위의 `example-backend`만 보더라도 서비스 하나를 만들기 위해서 비슷하게 생긴 디렉터리를 4개나 만들어야 합니다. 글을 작성하고 있는 지금은 ECS 관련 leaf만 90개가 넘습니다.

그럼에도 이렇게 나누어 둔 이유는 제가 `example-backend`의 test 환경을 수정하는 경우, 테라폼을 통해서 변경될 내용을 확인할 때도 해당 서비스의 test 환경에 대한 내용만 보고 싶었기 때문입니다. 하나의 state에서 관리하는 리소스가 적다 보니 `terraform plan`을 실행하는 데 걸리는 시간도 짧아졌습니다. 비슷한 디렉터리를 여러 개 만들어 주는 작업은 코딩 에이전트의 도움을 많이 받을 수 있었습니다.

저희는 PR을 올리면 변경된 디렉터리별로 `terraform plan`을 실행하고, PR에 `atlantis apply`라는 코멘트를 남기면 실제로 적용해 주는 [Atlantis](https://www.runatlantis.io/)라는 오픈소스를 사용하고 있습니다. 이때 Atlantis에서 하나의 프로젝트로 인식하는 단위도 leaf입니다.

이렇게 해 두면 디렉터리별로 승인 여부를 다르게 설정하기도 편합니다. 당시에는 dev, test, stage 환경의 ECS 서비스는 별도의 승인 없이 적용할 수 있도록 하고, prod 환경이나 DB, 네트워크와 관련된 디렉터리는 `CODEOWNERS`를 지정하여 리뷰를 받도록 하였습니다.

![여러 leaf에 걸친 PR에 Atlantis가 leaf별 apply 명령어를 코멘트로 남긴 모습](images/atlantis-apply-comments.png)

위 이미지는 일본팀 프로덕트 엔지니어분이 올려 주신 PR에 제가 적용 방법을 코멘트로 남겨 드린 내용입니다. 하나의 PR에서 여러 leaf를 수정하다 보니 apply 명령어를 무려 9번이나 입력해야 했습니다.

이런 경우에는 잘게 나누어 놓은 것이 오히려 불편하기도 합니다. 다행히 팀원분들이 Claude Code와 같은 터미널 기반의 코딩 에이전트를 많이 사용하고 계셔서, `gh api`를 통해서 PR에 코멘트를 남기는 작업도 에이전트에 요청할 수 있었습니다. 한꺼번에 적용하기 부담스러운 경우에는 test, stage, prod 순으로 하나씩 적용하면서 확인할 수도 있었습니다.

### 2.3 ECS 서비스 모듈 - 인프라 설정과 배포를 나누기

테라폼 코드에서도 모듈의 재사용성을 높이고, 반복되는 코드를 줄이기 위해서 ECS 서비스를 구성하는 리소스를 `ecs_app_service` 모듈 하나로 묶었습니다. 이 모듈 하나가 다음 리소스를 모두 만들도록 처음에 설정해두었습니다.

- ECR 레포지토리(server, proxy)와 라이프사이클 정책
- 작업 정의와 ECS 서비스
- ALB 타깃 그룹과 리스너 룰(공용 ALB 모드 / 전용 ALB 모드)
- CloudWatch 로그 그룹, 서비스 보안 그룹, Route 53 레코드

새로운 ECS 서비스가 필요하면 같은 환경에서 운영 중인 서비스의 디렉터리를 하나 복사한 뒤 `terraform.tfvars`에 있는 값들을 변경해 주면 됩니다. 매번 코딩 에이전트에게 어떤 디렉터리를 참고해서 어떤 값들을 변경해 달라고 설명해 주어야 하는 부분은 `/provisioning`이라는 Claude Code 스킬로 만들어 두었습니다. 팀원분들도 해당 스킬을 사용해서 직접 PR을 올리실 수 있습니다.

```hcl
# ecs/example-backend/prod_apnortheast2/main.tf
module "service" {
  source = "../../../modules/ecs_app_service"

  service_name = var.service_name

  image_config = {
    ecr_server_repo = var.ecr_server_repo
    image_tag       = var.image_tag # 최초 1회 부트스트랩에만 쓰인다
  }

  task_config_optional = {
    task_cpu          = var.task_cpu
    task_memory       = var.task_memory
    desired_count     = var.desired_count
    health_check_path = var.health_check_path
  }

  shared_alb_config = {
    existing_listener_arn = var.existing_listener_arn
    rule_host_headers     = var.rule_host_headers
  }

  deployment_circuit_breaker = true
}
```

#### apply가 곧 배포가 되는 문제

저는 처음에 ECS 서비스를 테라폼으로 관리하게 되면 당연히 작업 정의(Task Definition)도 같이 관리하면 되겠다고 생각했습니다. 실제로 위의 모듈에도 작업 정의를 생성하는 부분이 포함되어 있습니다.

그런데 이렇게 해 두니 환경 변수를 하나 추가하기 위해서 테라폼을 apply하면 새로운 작업 정의가 등록되고, ECS 서비스가 해당 revision을 바라보게 되면서 배포까지 진행되었습니다. 여러 서비스에 공통으로 적용해야 하는 환경 변수가 하나 생기면 해당 서비스들을 모두 재배포하게 되는 셈입니다.

이미지 태그도 문제가 되었습니다. 예를 들어 제가 처음 서비스를 구축할 때 `image_tag`에 넣어 둔 값이 `v1`이고, 이후 개발자분들이 여러 번 배포를 진행하여 현재 `v5`가 실행되고 있다고 가정해 보겠습니다. 제가 환경 변수 하나를 추가하면서 기존 테라폼 코드에 있던 `v1`으로 작업 정의를 새로 등록하면, 의도치 않게 애플리케이션까지 예전 버전으로 롤백하게 됩니다.

이러한 이유로 인프라 설정을 변경하는 작업과 실제로 애플리케이션을 배포하는 작업을 분리하기로 하였습니다.

#### 테라폼이 관리하지 않기로 한 것

테라폼에는 `ignore_changes`라는 옵션이 있습니다. 리소스를 처음 생성할 때는 코드에 작성한 값을 사용하되 이후에 해당 값이 변경되더라도 테라폼에서 이를 원복하지 않도록 하는 옵션입니다.

```hcl
# modules/ecs_app_service/service.tf
resource "aws_ecs_service" "this" {
  # ...
  lifecycle {
    # 실행 중인 revision은 CI가, 태스크 수는 오토스케일링이 바꾼다
    ignore_changes = [desired_count, task_definition]
  }
}

# modules/ecs_app_service/task_definition.tf
resource "aws_ecs_task_definition" "this" {
  # ...
  lifecycle {
    # 최초 1회 부트스트랩 이후 컨테이너 정의는 CI가 소유한다
    ignore_changes = [container_definitions]
  }
}
```

처음에 예시로 들었던 태스크 수가 여기에 해당합니다. 트래픽이 많아져서 오토스케일링을 통해 태스크가 5개까지 늘어났는데 제가 다른 작업을 하면서 apply를 했다고 해서 다시 3개로 줄어들면 안 되기 때문에 `desired_count`를 추가하였습니다.

마찬가지로 배포를 진행하면서 변경되는 ECS 서비스의 `task_definition`과 작업 정의의 `container_definitions`도 추가하였습니다. 이렇게 하고 나니 배포할 때마다 테라폼 코드에 이미지 태그를 업데이트해 줄 필요는 없어졌습니다. 다만 앞에서 예로 들었던 환경 변수를 추가하는 작업은 어디서 진행할지 정해야 했습니다.

### 2.4 작업 정의를 S3에서 관리하기

![작업 정의 카드를 S3 상자에 모아 두는 모습](images/taskdefs-in-s3.png)

개인적으로 ECS를 테라폼으로 이관하면서 가장 많이 고민했던 부분입니다. 애플리케이션을 배포할 때마다 작업 정의에 있는 이미지 태그는 변경되어야 하고, 그 외에 CPU나 메모리, 환경 변수와 같은 설정들은 테라폼 레포지토리에서 한 번에 관리하고 싶었습니다.

#### 첫 번째 고민 - 레포마다 있는 task-definition.json

![GitHub Actions에서 제공하는 Deploy to Amazon ECS 워크플로 템플릿](images/deploy-to-ecs-template.png)

GitHub Actions로 ECS에 배포할 때 가장 흔한 방법은 GitHub이 제공하는 Deploy to Amazon ECS 템플릿입니다. `amazon-ecs-render-task-definition` 액션이 **애플리케이션 레포에 들어 있는** `task-definition.json`의 이미지만 새 태그로 바꾸고, `amazon-ecs-deploy-task-definition` 액션이 그 파일을 새 revision으로 등록해 배포합니다.

```yaml
# 기존: 앱 레포의 workflow
- uses: aws-actions/amazon-ecs-render-task-definition@v1
  with:
    task-definition: task-definition.json # 앱 레포 안의 파일
    container-name: server
    image: ${{ steps.build.outputs.image }}
- uses: aws-actions/amazon-ecs-deploy-task-definition@v2
  with:
    task-definition: ${{ steps.render.outputs.task-definition }}
    service: example-backend-prod
    cluster: prod-cluster
```

예전에 Datadog을 통해서 Node.js의 이벤트 루프나 가비지 컬렉터와 관련된 메트릭을 확인하기 위해 `DD_RUNTIME_METRICS_ENABLED`라는 환경 변수를 추가해야 하는 일이 있었습니다. 작업 정의에 환경 변수 한 줄만 추가해 주면 되는 굉장히 간단한 작업인데, 서비스가 10개라면 제가 각각의 레포지토리에 들어가서 PR을 10개 올려야 합니다. 이후에 어떤 서비스까지 적용이 되었는지 확인하려면 또 각각의 레포지토리에 들어가 봐야 했습니다.

#### 두 번째 고민 - 테라폼이 등록한 최신 revision을 CI가 가져오기

처음 떠올린 방법은 작업 정의를 테라폼의 `aws_ecs_task_definition` 리소스로 관리하고, CI는 레포의 파일 대신 AWS CLI로 ECS에 등록된 최신 revision을 가져와 이미지만 바꿔 배포하는 것이었습니다.

```bash
# CI에서 최신 revision을 가져와 이미지만 바꾸는 방식
aws ecs describe-task-definition \
  --task-definition example-backend-prod \
  --query taskDefinition > task-definition.json
```

이렇게 하면 애플리케이션 레포지토리에서 작업 정의 파일을 제거할 수는 있었습니다. 다만 환경 변수를 하나 추가하기 위해서도 해당 서비스의 ECS 모듈을 확인해야 했습니다. 개발자분들이 기존에 JSON 파일을 직접 수정하시던 것처럼, 작업 정의만 따로 모아 두고 수정할 수 있도록 하면 좋겠다는 생각이 들었습니다.

#### 세 번째 고민 - 작업 정의만 모아서 S3에 올리기

결국 작업 정의만 따로 떼어서 한곳에 모아야 한다는 결론에 이르렀고, 그 한곳으로 고른 것이 S3입니다. 환경마다 `s3/ecs-taskdefs/<환경>_<리전>/` leaf 하나를 두고, 그 아래 `taskdefs/`에 서비스별 JSON 파일을 둡니다. 테라폼은 이 파일(.json)들을 S3 버킷에 그대로 업로드하는 역할을 합니다.

```hcl
# s3/ecs-taskdefs/prod_apnortheast2/main.tf
resource "aws_s3_object" "taskdef" {
  for_each = fileset("${path.module}/taskdefs", "*.json")

  bucket = aws_s3_bucket.taskdefs.id
  key    = "taskdefs/${each.value}"
  source = "${path.module}/taskdefs/${each.value}"
  etag   = filemd5("${path.module}/taskdefs/${each.value}") # 내용이 바뀐 파일만 다시 올린다
}
```

이제 애플리케이션이 배포될 때, S3의 JSON을 가져와서 이미지 태그만 커밋 SHA로 바꾼 뒤 새 revision을 등록하고 배포하는 구조가 되었습니다.

![작업 정의는 테라폼 레포에서 수정해 Atlantis로 S3에 올리고, 앱 레포에 push하면 CI가 S3에서 작업 정의를 가져와 이미지만 바꿔 ECS 서비스에 배포하는 흐름](images/taskdef-s3-flow.png)

위에서 말씀드렸던 `DD_RUNTIME_METRICS_ENABLED`를 추가하는 작업을 예로 들면, 이제는 테라폼 레포지토리에서 해당하는 서비스들의 JSON 파일을 수정하여 PR을 하나만 올리면 됩니다. 이 PR을 apply하더라도 S3에 있는 파일만 변경되기 때문에, 서비스별로 배포하는 시점은 다르게 가져갈 수 있습니다.

참고로, plan에는 작은 디테일이 하나 있습니다. 지금처럼 파일을 `source`와 `etag`(`filemd5()`)로 넘기면 JSON을 고쳐도 plan에는 `etag` 해시가 바뀌었다는 것만 보이는데, `content = file(...)`처럼 파일 내용을 문자열로 넘기면 테라폼이 이를 JSON으로 알아보고 어떤 값이 바뀌었는지까지 plan에서 보여 줍니다. 다만 작업 정의는 이미 git에 JSON 파일로 있어 PR diff에서 변경 내용이 그대로 보이고, 요즘은 그 diff를 AI 에이전트가 먼저 리뷰하는 경우가 많아져서 굳이 이 방식을 쓰지는 않았습니다.

### 2.5 결과

![6월부터 11월까지 테라폼 레포에 커밋한 사람 수가 2명에서 15명까지 늘어난 월별 추이](images/terraform-commit-authors.png)

6월에는 테라폼 레포지토리에 커밋을 남긴 사람이 2명이었는데 11월에는 15명까지 늘어났습니다. 개발자분들도 평소에 애플리케이션을 개발하실 때와 마찬가지로 GitHub에서 PR을 올리고 리뷰를 받은 뒤, Atlantis를 통해서 직접 인프라에 적용하고 계십니다.

![PR 한 건으로 바꾼 작업 정의 수 상위 10건 - DD_SERVICE·DD_ENV 주입 PR 하나가 작업 정의 52개를 바꿨다](images/taskdef-changes-per-pr.png)

실제로 Datadog 설정 중 `DD_SERVICE`와 `DD_ENV`를 추가할 때는 하나의 PR에서 52개의 작업 정의를 수정하였습니다. 이 외에도 기존에 nginx와 ALB를 같이 사용하고 있던 서비스들을 정리하거나 환경 변수를 주입하는 방식을 변경할 때도 많은 도움이 되었습니다.

![주별 테라폼 레포 커밋을 본인과 다른 팀원으로 나눈 그래프 - 방학 기간에도 다른 팀원의 커밋이 이어졌다](images/weekly-commits-by-author.png)

팀스파르타에는 방학이라는 제도가 있습니다. 저도 10월 중순에 방학을 사용해서 일주일 정도 쉬었는데요. 위 그래프에서 해당 기간의 커밋 내역을 확인해 보니 총 6명의 팀원분들이 테라폼 레포지토리에 28개의 커밋을 남겨 주셨습니다.

---

## 3. 공용 GitHub Actions 파이프라인

![platform-workflows라는 공용 장치에 빌드·배포·롤백 카드를 꽂아 여러 서비스를 같은 방식으로 배포하는 모습](images/platform-workflows.png)

작업 정의를 S3에 올려 두었으니 이제는 배포할 때 S3에서 해당 파일을 가져오기만 하면 됩니다. 그런데 이 작업을 하려면 결국 제가 각각의 애플리케이션 레포지토리에 들어가서 배포하는 부분을 수정해 주어야 했습니다.

### 3.1 서비스마다 달랐던 배포 방식

기존에 운영하고 있던 서비스 중 일부는 CodeDeploy를 사용하고 있었고, 비교적 최근에 만들어진 서비스들은 GitHub Actions를 사용하고 있었습니다.

GitHub Actions를 사용하면 PR을 머지하고 나서 배포가 잘 진행되고 있는지 GitHub에서 바로 확인할 수 있습니다. CodeDeploy의 경우 AWS 콘솔에 따로 들어가야 했고, 슬랙 웹훅을 연동하는 작업도 GitHub Actions 쪽이 좀 더 편했기 때문에 이참에 GitHub Actions로 통일하기로 하였습니다.

다만 GitHub Actions를 사용하는 서비스들도 아래와 같은 workflow를 복사해서 사용하다 보니 액션의 버전이나 작업 정의 파일의 위치, 슬랙 알림의 형태가 조금씩 달랐습니다. prod 환경에 배포하는 workflow 하나가 100줄이 넘는 경우도 많았습니다.

```yaml
# 기존 서비스 레포의 배포 job (요약)
steps:
  - uses: actions/checkout@v3
  - uses: aws-actions/configure-aws-credentials@v4
  - uses: aws-actions/amazon-ecr-login@v1
  - uses: docker/setup-buildx-action@v1
  # ... docker build & push
  - uses: aws-actions/amazon-ecs-render-task-definition@v1
  - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
  - uses: 8398a7/action-slack@v3
```

이렇게 되면 2.4에서 이야기한 작업 정의와 똑같은 문제가 생깁니다. 배포 알림의 형식을 바꾸거나 액션의 버전을 하나 올리려고 해도, 서비스 레포마다 같은 PR을 하나씩 올려야 했습니다.

### 3.2 platform-workflows - 배포를 한 레포에 모으기

GitHub Actions에는 다른 레포지토리에 작성해 둔 workflow를 그대로 가져다 쓸 수 있는 **재사용 가능한 워크플로우**(Reusable workflow)라는 기능이 있습니다. 공통으로 사용할 workflow에 `on: workflow_call`을 명시해 두고, 이를 사용하는 쪽에서 `uses`에 해당 레포지토리와 파일 경로를 작성해 주면 됩니다.

이를 활용하기 위해 `platform-workflows`라는 레포지토리를 하나 만들었습니다. 현재는 이미지 빌드(`docker-build`), ECS 배포(`ecs-deploy`), 마이그레이션(`ecs-migrate`), 롤백(`ecs-rollback`), Lambda 배포(`lambda-deploy`) 등을 관리하고 있고 패키지나 Docker 이미지를 스캔하는 workflow도 추가로 작업하고 있습니다.

아래는 실제로 애플리케이션 레포지토리에서 이를 가져다 사용하는 예시입니다.

```yaml
# 서비스 레포의 배포 workflow
jobs:
  build:
    uses: <org>/platform-workflows/.github/workflows/docker-build.yml@v1
    with:
      service_name: example-backend
      ecr_repository: example-backend
      image_tag: ${{ github.sha }}
      # ...

  deploy:
    needs: build
    uses: <org>/platform-workflows/.github/workflows/ecs-deploy.yml@v1
    with:
      service_name: example-backend
      environment: stage
      cluster: <cluster>
      task_definition_source: s3
      task_definition_s3_uri: s3://<bucket>/taskdefs/example-backend-stage.json
      terraform_managed_task_definition: true
      container_name: server
      image_uri: ${{ needs.build.outputs.image_uri }}
```

여기서 `task_definition_source: s3`가 2.4와 이어지는 부분입니다. `ecs-deploy`는 테라폼이 S3에 올려 둔 작업 정의를 내려받고, 그 안의 이미지만 방금 빌드한 이미지로 바꿔서 새 revision으로 등록한 뒤 배포합니다. 그래서 작업 정의의 CPU, 메모리, 환경 변수 같은 설정은 테라폼 레포가, 이미지는 배포 파이프라인이 맡는 구조가 됩니다.

서비스 레포는 `@v1` 태그를 바라보고 있어서, 공용 레포에서 배포 알림이나 배포 소요 시간 측정 같은 기능을 추가하고 `v1` 태그를 옮기면 모든 서비스에 한 번에 반영됩니다. 반대로 말하면 `v1`을 옮기는 순간 20개가 넘는 서비스에 그대로 퍼지기 때문에, 기존 호출부를 깨뜨리는 변경은 `v2`로 따로 내고 `v1.4.0`처럼 고정된 버전 태그도 함께 남겨 두어 문제가 생기면 바로 되돌아갈 수 있도록 했습니다.

### 3.3 workflow_dispatch - 인프라 변경과 배포를 따로 트리거하기

앞에서 작업 정의를 수정하고 나서 테라폼을 apply하더라도 바로 배포가 되지 않도록 설정해 두었습니다. 그러면 CPU나 메모리만 변경해서 바로 배포하고 싶은 경우에는 애플리케이션 레포지토리에 따로 커밋할 내용이 없는데요. 이런 경우에 사용하기 위해서 `push` 외에 `workflow_dispatch`를 추가해 두었습니다.

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch: # 인프라 변경 후 코드 변경 없이 재배포
```

그래서 테라폼 PR이 apply되어 S3의 작업 정의가 바뀌고 나면, 코드 변경 없이 Actions 탭에서 Run workflow를 누르거나 아래 명령어 한 줄로 재배포할 수 있습니다. 배포 workflow는 실행될 때마다 S3에서 작업 정의를 새로 가져오기 때문에, 이번 배포에는 테라폼에서 바꾼 설정이 그대로 담기게 됩니다. 급한 변경이 아니라면 굳이 재배포하지 않아도, 개발자분들의 다음 배포에 자연스럽게 함께 나가게 됩니다.

```bash
gh workflow run deploy-stage.yml --repo <org>/example-backend --ref main
```

덕분에 인프라 작업과 애플리케이션 배포는 서로를 기다리지 않고 따로 진행할 수 있게 되었습니다. 요즘은 Claude Code 같은 AI 에이전트가 테라폼 PR의 apply를 확인한 뒤 이 명령어로 재배포까지 이어서 해 주는 경우도 많은데요. 같은 서비스로 배포가 동시에 트리거되더라도, `ecs-deploy`에는 `ecs-<환경>-<서비스>` 단위의 `concurrency` 그룹이 걸려 있어서 먼저 들어온 배포가 끝날 때까지 다음 배포가 기다리도록 했습니다.

### 3.4 롤백

배포 파이프라인을 모으면서 롤백도 공용 workflow로 함께 만들었습니다. 일부 서비스는 ECS의 배포 서킷 브레이커(deployment circuit breaker)가 꺼져 있어서, 잘못된 배포가 나가면 자동으로 되돌아가지 않았는데요. 이런 서비스에서는 이전 이미지 태그를 찾아 다시 빌드하거나 콘솔에서 직접 작업 정의를 바꾸는 것 말고는 빠르게 되돌릴 방법이 마땅치 않았습니다.

`ecs-rollback`은 앞에서 본 구조 덕분에 단순하게 만들 수 있었습니다. `ecs-deploy`가 배포할 때마다 작업 정의의 새 revision을 등록하기 때문에, 롤백은 서비스가 바라보는 revision을 이전 번호로 돌려놓기만 하면 됩니다. 서비스 레포에는 아래처럼 `workflow_dispatch`로 실행하는 롤백 workflow를 하나 두고, `target_revision`을 비워 두면 직전 revision으로, 숫자를 넣으면 그 revision으로 되돌아가도록 했습니다.

```yaml
# 서비스 레포의 rollback workflow
on:
  workflow_dispatch:
    inputs:
      target_revision:
        description: "되돌릴 작업 정의 revision (비우면 직전 revision)"
        required: false

jobs:
  rollback:
    uses: <org>/platform-workflows/.github/workflows/ecs-rollback.yml@v1
    with:
      service_name: example-backend
      environment: prod
      target_revision: ${{ inputs.target_revision }}
      # ...
```

공용 workflow 안에서는 현재 서비스가 쓰는 작업 정의의 revision을 읽어 되돌아갈 revision을 정하고, 그 revision이 아직 `ACTIVE` 상태인지 확인한 다음 서비스를 업데이트합니다.

```bash
current_arn="$(aws ecs describe-services --cluster "$CLUSTER" --services "$SERVICE" \
  --query 'services[0].taskDefinition' --output text)"
family_rev="${current_arn##*/}"   # example-backend:42
family="${family_rev%:*}"
current_rev="${family_rev##*:}"
target_rev="${TARGET_REVISION:-$((current_rev - 1))}"

aws ecs update-service --cluster "$CLUSTER" --service "$SERVICE" \
  --task-definition "${family}:${target_rev}"
```

한 가지 주의할 점은 revision 단위로 되돌린다는 것입니다. revision에는 이미지뿐만 아니라 그 시점의 CPU, 메모리, 환경 변수 같은 설정도 함께 들어 있어서, 롤백하면 이미지와 설정이 함께 이전으로 돌아갑니다. 그래서 설정만 되돌리고 싶을 때는 롤백 대신 테라폼 레포에서 작업 정의를 고친 뒤 3.3의 방식으로 재배포하도록 안내하고 있습니다. 롤백도 배포와 같은 `concurrency` 그룹을 쓰기 때문에, 배포가 진행되는 도중에 롤백이 끼어들어 서로 엉키는 일은 없습니다.

### 3.5 결과

기존에는 서비스마다 배포가 완료되었을 때 슬랙으로 받아 보는 알림의 형태가 달랐는데, 지금은 백엔드 서비스들의 배포 알림을 아래와 같이 동일한 형식으로 받아 보고 있습니다.

![공용 파이프라인으로 통일된 Slack 배포 알림 - 서비스·커밋 메시지·작성자·job·소요 시간·ref가 같은 형식으로 표시된다](images/slack-deploy-notifications.png)

처음에는 배포가 완료되면 해당 서비스를 담당하고 있는 파트의 팀원분들을 태그하도록 해 두었습니다. 이후에 test나 stage 환경에 배포할 때는 배포한 사람만 태그해 줄 수 없겠냐는 의견을 받았는데요. 예전 같았으면 이 작업을 하기 위해서도 각각의 레포지토리에 PR을 올려야 했을 텐데, `platform-workflows`에서 한 번만 수정해 주면 되었습니다.

Lambda가 먼저 배포되어야 하는 경우나 하나의 레포지토리에서 백엔드를 배포한 이후에 프론트엔드를 배포해야 하는 경우에도 이러한 순서를 미리 workflow로 작성해 두고 가져다 사용할 수 있도록 하였습니다.

![모노레포의 prod 배포 실행 화면 - 백엔드 빌드와 Vercel 프로덕션 빌드 대기가 끝나면 백엔드를 배포하고, 그다음 프론트엔드 4개를 promote한다](images/monorepo-deploy-run.png)

또한 GitHub Actions의 Summary에 각 스텝별로 소요된 시간을 남겨 두었습니다. 평소보다 배포가 오래 걸리는 경우 이미지를 빌드하는 데 시간이 오래 걸렸는지, ECS에서 새로운 태스크가 뜨기까지 오래 걸렸는지 확인할 수 있습니다.

![7월부터 11월까지 표준 파이프라인의 총시간·빌드·배포 구간 중앙값 추이 - 9월 이후 세 구간 모두 20% 이상 단축](images/pipeline-stage-durations.png)

위 그래프는 이미지 빌드와 ECS 배포를 한 번씩 진행한 638건의 배포를 대상으로, 각 구간별로 소요된 시간의 중앙값을 월별로 나타낸 것입니다. 8월과 9월 사이에 배포 시간이 꽤 많이 줄어든 것을 확인하실 수 있는데요. 9월 초에 공용 workflow에서 두 가지 작업을 진행하였습니다.

9월 3일에는 ECS 서비스가 안정화되었는지 확인하는 주기를 수정하였습니다. AWS SDK의 waiter가 서비스 상태를 확인하는 간격을 최대 120초까지 늘리다 보니, 이미 배포가 완료되었는데도 GitHub Actions에서는 길게는 2분을 더 기다리는 경우가 있었습니다. `wait-max-delay-seconds`를 15초로 설정해 주었고 배포에 걸리는 시간은 4분 33초에서 3분 39초로 줄었습니다.

9월 7일에는 Docker 레이어 캐시를 저장하는 곳을 GitHub Actions에서 ECR로 변경하였습니다. 이 외에도 provenance와 SBOM 어테스테이션을 생성하는 데만 중앙값 기준 18초가 소요되고 있어 해당 옵션을 껐습니다. 빌드에 걸리는 시간은 2분 24초에서 1분 56초로 줄었습니다.

7월에는 빌드부터 배포까지 총 7분 22초가 걸렸는데 11월에는 5분 48초가 걸렸습니다. 개인적으로 이 작업을 하면서 가장 편했던 점은 20개가 넘는 서비스에 동일한 작업을 하면서 애플리케이션 레포지토리에는 PR을 하나도 올릴 필요가 없었다는 점입니다. 공용 레포지토리에서 작업을 진행하고 `v1` 태그를 옮겨 주면 각 서비스가 다음에 배포될 때부터 적용되었습니다.

---

## 마치며

![설계도를 든 개발자와 AI 에이전트가 함께 다음 목적지를 향해 걸어가는 모습](images/closing.png)

처음에 테라폼을 도입하고 나서는 반나절 정도 걸리던 작업을 한 시간 이내에 처리할 수 있게 되었다는 점이 굉장히 만족스러웠습니다. 그런데 막상 이번 글을 작성하면서 가장 기억에 남는 부분은 제가 방학을 사용하고 있던 일주일 동안 다른 팀원분들이 남겨 주신 28개의 커밋이었습니다.

제가 한 시간 안에 처리할 수 있는 일이라도 제가 방학에서 돌아올 때까지 기다리셔야 한다면, 요청하신 분 입장에서는 일주일이 걸리는 일입니다. 그런 의미에서 팀원분들이 필요할 때 직접 인프라를 구축해서 사용하고 계신다는 점이 개인적으로 가장 뿌듯했습니다.

물론 팀원분들이 직접 테라폼 PR을 올리기 시작하시면서 제가 리뷰해야 하는 PR도 많아졌습니다. [다음 글]({{< ref "/posts/teamsparta-infra-retrospective-2" >}})에서는 이 PR들을 리뷰하는 에이전트를 만들게 된 계기와, 환경 변수 주입 방식을 변경하고 Datadog을 테라폼으로 관리하면서 고민했던 내용들을 작성해 보려고 합니다.

긴 포스팅 읽어 주셔서 감사합니다.
