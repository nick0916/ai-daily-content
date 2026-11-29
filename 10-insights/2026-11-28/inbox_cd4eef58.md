---
id: inbox_cd4eef58
date: 2026-11-28
source_ref: "[[00-inbox/2026-11-28/0258-infoq-main-aws-introduces-centralized-workforce-acc-ed49]]"
title: "AWS Introduces Centralized Workforce Access to IAM Roles Across Accounts"
url: https://www.infoq.com/news/2026/11/aws-centralized-workforce-access/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-11-28T07:57:00+00:00
fetched_at: 2026-11-29T03:12:14.480015+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓公司一次把員工與群組指派到跨帳號既有的 IAM 角色，不用逐帳號手動設定。 **Why** 多帳號組織中，員工存取 IAM 角色常需逐帳號處理，個人身分歸屬與稽核不易。 **How** 集中指派員工使用者與群組到既有 IAM 角色，同時保留自訂 trust policy 與 ABAC 設定。 **What** AWS 推出 Account Access Manager，可在整個組織內集中指派員工存取既有 IAM 角色，並改善個人身分歸屬與可稽核性。"
key_points:
  - "AWS 新增 Account Access Manager，集中指派 workforce 使用者與群組到跨帳號既有 IAM 角色"
  - "保留自訂 trust policy 與 ABAC 設定"
  - "改善個別身分歸屬（attribution）與稽核能力"
tags: [aws, iam, account-access-manager, workforce-access, auditability]
topics: [security]
importance: 2
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## AWS Introduces Centralized Workforce Access to IAM Roles Across Accounts

讓公司一次把員工與群組指派到跨帳號既有的 IAM 角色，不用逐帳號手動設定。

**Why** 多帳號組織中，員工存取 IAM 角色常需逐帳號處理，個人身分歸屬與稽核不易。

**How** 集中指派員工使用者與群組到既有 IAM 角色，同時保留自訂 trust policy 與 ABAC 設定。

**What** AWS 推出 Account Access Manager，可在整個組織內集中指派員工存取既有 IAM 角色，並改善個人身分歸屬與可稽核性。

### 重點
- AWS 新增 Account Access Manager，集中指派 workforce 使用者與群組到跨帳號既有 IAM 角色
- 保留自訂 trust policy 與 ABAC 設定
- 改善個別身分歸屬（attribution）與稽核能力

**原文：** [infoq-main](https://www.infoq.com/news/2026/11/aws-centralized-workforce-access/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

AWS recently introduced Account Access Manager to centrally assign workforce users and groups to existing IAM roles across an organization, preserving custom trust policies and ABAC configurations while improving individual identity attribution and auditability. By Renato Losio

</details>