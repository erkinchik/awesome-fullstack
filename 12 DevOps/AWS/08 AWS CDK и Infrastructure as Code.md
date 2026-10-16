---
status: 🔴 не начал
---
# AWS CDK и Infrastructure as Code

> [!core] Одной фразой
> Infrastructure as Code — инфраструктура описана в коде и хранится в git, а не настраивается кликами в консоли. AWS CDK позволяет писать её на TypeScript, а затем превращает код в шаблон CloudFormation и разворачивает его.

## Как работает

**Основные понятия:**
- **App** — корень CDK-проекта, содержит один или несколько stacks;
- **Stack** — единица деплоя, превращается в один стек CloudFormation;
- **Construct** — переиспользуемый блок: от одного ресурса до целого сервиса с балансировщиком.

**Цикл работы:**
```bash
# once per account and region: creates resources CDK needs for deploys
cdk bootstrap
cdk synth       # TypeScript → CloudFormation template
cdk diff        # what will change compared to the deployed stack
cdk deploy      # apply changes through CloudFormation
cdk destroy     # delete the stack
```

## Пример: бакет и функция с правами

```ts
import { App, Stack, RemovalPolicy } from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as lambda from 'aws-cdk-lib/aws-lambda';

const app = new App();
const stack = new Stack(app, 'UploadsStack', {
  env: { region: 'eu-central-1' },
});

const bucket = new s3.Bucket(stack, 'Uploads', {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  removalPolicy: RemovalPolicy.RETAIN, // keep data if the stack is deleted
});

const fn = new lambda.Function(stack, 'Resize', {
  runtime: lambda.Runtime.NODEJS_20_X,
  handler: 'index.handler',
  code: lambda.Code.fromAsset('dist/resize'),
});

bucket.grantReadWrite(fn); // generates a least-privilege IAM policy
```

**Почему так:**
1. `grantReadWrite` сам создаёт IAM-политику только на этот бакет. В сыром CloudFormation этот JSON пришлось бы писать вручную.
2. `RemovalPolicy.RETAIN` защищает данные: при удалении стека бакет останется.
3. `cdk diff` перед `deploy` показывает, что изменится и что будет удалено, — это ревью инфраструктуры как обычного кода.

> [!interview] На собесе спросят
> - **«Зачем CDK, если есть CloudFormation?»** Обычный язык программирования, переиспользуемые constructs, высокоуровневые абстракции вроде `grant*`. Результат всё равно CloudFormation, со всеми его откатами и отслеживанием состояния.
> - **«Как разделить dev, staging и production?»** Отдельные stacks, лучше в отдельных аккаунтах; параметры через context или конфиг в коде.
> - **«Чем IaC лучше настройки в консоли?»** Воспроизводимость, ревью изменений в pull request, история в git, одинаковые окружения.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое Infrastructure as Code и чем он лучше ручной настройки?
> - Как связаны CDK и CloudFormation?
> - Что такое App, Stack и Construct в CDK?
> - Зачем запускать `cdk diff` перед `cdk deploy`?
>
> Ответы — в [[AWS — карточки|карточках]] (колода `devops/aws`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Деплой приложения в AWS\|Деплой]] | [[00 AWS\|AWS]] | [[09 Cognito User Pool и Identity Pool\|Cognito]] |

**Подробно в справочнике:**
- [[AWS CDK Guide#What CDK is|What CDK is]]
- [[AWS CDK Guide#Core concepts|Core concepts]]
- [[AWS CDK Guide#Typical workflow|Typical workflow]]
- [[AWS CDK Guide#What interviewers often ask|What interviewers often ask]]
