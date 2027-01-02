---
id: inbox_2eb7e27c
date: 2026-12-10
source_ref: "[[00-inbox/2026-12-10/0330-cloudflare-blog-introducing-cloud-workload-security-a-po-fe31]]"
title: "Introducing Cloud Workload Security: A policy check before cloud changes"
url: https://blog.cloudflare.com/introducing-cloud-workload-security/
source: cloudflare-blog
published_at: 2026-12-10T14:00:00+00:00
fetched_at: 2027-01-02T03:33:16.421446+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "在雲端 API 請求送達雲端供應商前先做政策檢查，危險設定直接擋下，而不是上線後才告警。 **Why** 多數雲端資安工具在部署後才偵測錯誤設定（如資料庫公開、IAM 過寬），資源已上線、留下暴露窗口，還增加資安與開發的事後修補負擔。 **How** 在環境內部署 proxy，把 Terraform、CLI、SDK、CI/CD 的請求對應到同一個雲端操作（如 ec2:AuthorizeSecurityGroupIngress），用 Open Policy Agent 的 Rego 語言對請求參數評估政策；不合規就即時回傳可行動的回饋，合規才轉發。操作對照表隨各家 SDK 更新而自動更新，且與 proxy 軟體分開發布。 **What** Cloudflare 推出 Cloud Workload Security（CWS）公開 beta，支援 AWS、Google Cloud 與 Cloudflare API，技術來自 Kivera。範例包括：阻擋 Redshift PubliclyAccessible=true、阻擋 0.0.0.0/0 開放 SSH、要求 R2 bucket 必須指定 EU jurisdiction、限制只能呼叫公司核准帳號的 Lambda；事件資料可轉送 Splunk 等 SIEM。所有 Cloudflare 客戶皆可使用。"
key_points:
  - "CWS 在 API 請求路徑上擋下違規請求：例如 Redshift 叢集 PubliclyAccessible 必須明確設為 false，ModifyCluster 也不能改成 true，一條 Rego 政策涵蓋建立與後續修改"
  - "政策套用在請求而非工具：Terraform 與 Boto3 都會對應到 ec2:AuthorizeSecurityGroupIngress，對 0.0.0.0/0 的 SSH 規則同樣被擋，10.0.0.0/8 則可通過"
  - "執行期也能檢查目的地：用核准帳號清單阻擋 EC2 應用把客戶資料送到攻擊者帳號下的 Lambda；proxy 部署在自己的環境，日誌資料自己持有"
tags: [cloud-security, policy-as-code, open-policy-agent, rego, cloudflare, shift-left]
topics: [security]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Introducing Cloud Workload Security: A policy check before cloud changes

在雲端 API 請求送達雲端供應商前先做政策檢查，危險設定直接擋下，而不是上線後才告警。

**Why** 多數雲端資安工具在部署後才偵測錯誤設定（如資料庫公開、IAM 過寬），資源已上線、留下暴露窗口，還增加資安與開發的事後修補負擔。

**How** 在環境內部署 proxy，把 Terraform、CLI、SDK、CI/CD 的請求對應到同一個雲端操作（如 ec2:AuthorizeSecurityGroupIngress），用 Open Policy Agent 的 Rego 語言對請求參數評估政策；不合規就即時回傳可行動的回饋，合規才轉發。操作對照表隨各家 SDK 更新而自動更新，且與 proxy 軟體分開發布。

**What** Cloudflare 推出 Cloud Workload Security（CWS）公開 beta，支援 AWS、Google Cloud 與 Cloudflare API，技術來自 Kivera。範例包括：阻擋 Redshift PubliclyAccessible=true、阻擋 0.0.0.0/0 開放 SSH、要求 R2 bucket 必須指定 EU jurisdiction、限制只能呼叫公司核准帳號的 Lambda；事件資料可轉送 Splunk 等 SIEM。所有 Cloudflare 客戶皆可使用。

### 重點
- CWS 在 API 請求路徑上擋下違規請求：例如 Redshift 叢集 PubliclyAccessible 必須明確設為 false，ModifyCluster 也不能改成 true，一條 Rego 政策涵蓋建立與後續修改
- 政策套用在請求而非工具：Terraform 與 Boto3 都會對應到 ec2:AuthorizeSecurityGroupIngress，對 0.0.0.0/0 的 SSH 規則同樣被擋，10.0.0.0/8 則可通過
- 執行期也能檢查目的地：用核准帳號清單阻擋 EC2 應用把客戶資料送到攻擊者帳號下的 Lambda；proxy 部署在自己的環境，日誌資料自己持有

**原文：** [cloudflare-blog](https://blog.cloudflare.com/introducing-cloud-workload-security/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Most cloud security tools detect misconfigurations after deployment. Whether it is a database left public or an overly permissive IAM policy, by the time an alert fires, the risky resource is already live — adding to a backlog of issues for security teams to investigate, and developers to fix retroactively. Beyond the operational drag, this reactive approach leaves a window of exposure, and particularly for teams under strict compliance requirements, that window of exposure is simply not acceptable. Cloud Workload Security (CWS) takes a different approach by moving the security check directly into the API request path. Today, we are introducing CWS in beta with support for AWS, Google Cloud, and Cloudflare APIs. Bringing Kivera’s technology to Cloudflare, CWS operates as a proxy deployed locally within your environment, ensuring you maintain full ownership of your data and logs. It evaluates the API calls made by developers, CI/CD pipelines, or workloads against your defined guardrails. If a request breaks policy, it is blocked inline, returning actionable feedback to the caller. Developers get immediate feedback to fix their deployment code before the infrastructure is ever created, stopping misconfigurations at the source. Meanwhile, security teams can forward all event data directly to SIEMs like Splunk for centralized auditing. Different tools, the same cloud APIs There are countless ways a developer can deploy to the cloud. They might run a set of CLI commands, apply a Terraform template, write code with a cloud SDK, or deploy through an enterprise CI/CD pipeline. Whatever the tooling choice, each deployment results in many API calls being executed by the cloud provider. An API call can pass every native authorization check and still create an unsafe resource. An unencrypted database, a publicly accessible function, or missing resource tags are just a few common examples of the thousands of possible misconfigurations. CWS introduces a control point into the API call path to ensure the resource being created or modified complies with policy. Stop risky deployments before they take effect Take a cluster in Amazon Redshift, a popular data warehousing service. If a developer accidentally sets the PubliclyAccessible parameter to true , the cloud provider will create the cluster exactly as requested, potentially making the company’s data warehouse publicly reachable. A later security scan may detect the misconfiguration as a breach of policy, but only after the risky resource is already live. CWS moves that decision into the request path instead. It checks the API calls before they reach the cloud provider, blocks the risky create request, and returns feedback so the developer can correct the parameter and redeploy. The misconfigured cluster is never deployed publicly, so there’s no exposed resource to remediate. The diagram below shows this example with CWS in the workflow. On the first attempt, CWS identifies that the request enables public access — a breach of policy. It blocks the create request and tells the developer why. The developer now updates their deployment code and redeploys. The corrected request passes CWS’s policy evaluation and continues to AWS for execution. The cluster is created without any public exposure, in line with policy. While detection still has an important role in a layered security model, CWS reduces alert and remediation toil by preventing the misconfiguration in the first place. Developers receive immediate feedback so they can fix the problem in their deployment code. Those fixes carry forward into future deployments, improving security posture beyond the initial blocked request. Apply policy to the request, not the tool Permission to change a resource doesn’t necessarily constrain how it can be configured. An AWS identity and access management (IAM) policy can grant a deployment pipeline permission to add security group rules without restricting the ports or source IP ranges those rules allow. The diagram below shows the same change made through Terraform and Boto3, the AWS SDK for Python. Both attempt to open Secure Shell (SSH) access on port 22 from any IPv4 address ( 0.0.0.0/0 ). CWS maps both attempts to the same AWS operation, ec2:AuthorizeSecurityGroupIngress , and evaluates the request parameters against the same policy. It blocks both requests containing the public range. If the private range 10.0.0.0/8 were specified instead, the request would pass the CWS policy check and continue to AWS, where AWS’s own permissions still apply. The same policy could be extended to block the IPv6 equivalent range (::/0) and protect against later changes through ec2:ModifySecurityGroupRules . With the checks applied at the API request level, developers can use the tools that fit their workflows without security teams having to reimplement the guardrails for each one. The same approach applies to Cloudflare APIs. For example, a team with EU data residency requirements can configure a CWS policy to block R2 bucket-creation requests that do not specify the EU jurisdiction. CWS checks that setting in requests made through the Cloudflare REST API, before the bucket is created. Check the destination, not just the endpoint The same checks extend beyond deployments to the API calls workloads make at run time. An application running on an Amazon EC2 instance might send customer records to an AWS Lambda function for processing. If the application is compromised, an attacker could try to send those records to a function in their own AWS account, using their own credentials. A network rule that allows access to the Lambda API endpoint does not distinguish between trusted and untrusted destination accounts. With CWS in the request path, a policy checks the destination account against a list of approved corporate accounts. As shown in the diagram below, a request to a function in a corporate account is allowed, while a request to a function in an unapproved account is blocked before the records are sent. This risk isn’t unique to any particular cloud provider. A core principle of Cloud Workload Security is that allowing access to a cloud service doesn’t mean every account or tenant for that service is a trusted destination. Define the policy, choose how it applies Different applications and teams have different risk profiles. You might require sensitive production workloads to remain private while allowing public access for your public website. CWS uses filters to apply the right policies to each, rather than imposing the same restrictions on every request. Filters can match customizable identities, known as “workloads" in CWS, built from the caller’s cloud account, credentials, source network, or other request attributes. These identities let you apply controls to particular individuals, teams, or workloads. CWS also uses an operation map (discussed below) to let you target specific cloud services and API operations, so a policy can cover a single action or a broader set of related changes. When a request matches a policy’s filters, Rego determines whether it’s allowed. Rego is the powerful policy language used by Open Policy Agent, with a wide range of built-in functions . You can combine these functions into reusable rules that express your organization’s security requirements, from checking a single parameter to evaluating complex combinations of request values. package policy.redshift_public_access

default valid := false

# CreateCluster must explicitly disable public access.
valid if {
 input.application.operation == "CreateCluster"
 input.http.request.body.PubliclyAccessible == false
}

# ModifyCluster must not enable public access.
valid if {
 input.application.operation == "ModifyCluster"
 not input.http.request.body.PubliclyAccessible
} The policy above enforces the Redshift guardrail from our earlier example. It only allows requests for Redshift CreateCluster when PubliclyAccessible is explicitly set to false . Any subsequent ModifyCluster requests can update other settings or reapply false , but cannot change it to true . This prevents public access from being enabled both during creation and through later updates all within a single policy. The same approach applies to Cloudflare APIs. For workloads that must store data in the European Union, CWS can require R2 bucket-creation requests to explicitly select the EU jurisdiction. Requests that omit the jurisdiction or select another value are blocked before the bucket is created. This check is particularly useful at creation time because an R2 bucket’s jurisdiction cannot be changed later. package policy.cloudflare_r2_jurisdiction

default valid := false

# Require new R2 buckets to use the EU jurisdiction.
valid if {
 input.http.request.headers["cf-r2-jurisdiction"] == "eu"
} How Cloud Workload Security works Because CWS runs in your own cloud account, you control where it sits and which traffic passes through it. You may start by routing requests from deployment tools through CWS, extend enforcement to cloud API calls made by workloads, or make it the required path for cloud API traffic leaving your environments. The choice is yours. When a request reaches the proxy, CWS maps it to a recognizable cloud-provider operation, such as the AWS IAM action redshift:CreateCluster from our earlier example. You can scope policies using familiar actions rather than matching HTTP methods, hosts, and paths yourself. Together with workload scoping, these mappings help CWS select the relevant policies for each request, avoiding unnecessary policy evaluation. When cloud providers introduce new features and services, they update their SDKs to support the corresponding API changes. Those SDK releases automatically trigger updates to CWS’s operation map, keeping coverage closely in step with provider releases so you can apply guardrails to new capabilities as you adopt them. Mapping updates are distributed independently of the proxy software, so extending coverage does not require redeploying the proxy. The proxy pulls configuration, policies, and the latest operation mappings from the Cloudflare control plane, then uses those local copies to evaluate requests within your environment. Policy decisions happen on the proxy, directly in the request path. Get started with Cloud Workload Security Cloud Workload Security is available in open beta to all Cloudflare customers. Set up a Cloudflare One account , deploy the CWS proxy , and start applying policies.

</details>