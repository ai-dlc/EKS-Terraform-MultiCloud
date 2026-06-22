# AWS EKS + Terraform マルチクラウド構成

## プロジェクト概要

Terraform を使用して AWS EKS (Elastic Kubernetes Service) を IaC (Infrastructure as Code) で構築。  
VPC・Subnet・NAT Gateway・IRSA・aws-auth まで完全自動化。  
AKS (Azure)・GKE (Google) との比較学習も含む。

## 技術スタック

- **IaC**: Terraform 1.x + terraform-aws-modules
- **クラウド**: AWS (EKS, VPC, IAM) / Azure AKS / GCP GKE
- **Kubernetes**: EKS 1.26 / Managed Node Group (t2.medium)
- **ネットワーク**: VPC + NAT Gateway + Public/Private Subnet
- **認証**: IRSA (IAM Roles for Service Accounts)
- **Ingress**: AWS ALB Controller / NGINX Ingress Controller
- **Helm**: aws-load-balancer-controller

## アーキテクチャ

```
VPC (10.0.0.0/16)
├── Public Subnet (us-east-1a/b) ← NAT Gateway, ALB
└── Private Subnet (us-east-1a/b) ← EKS Worker Nodes

EKS Cluster
├── Managed Node Group (min:1, max:5, desired:2, t2.medium)
├── IRSA (IAM Roles for Service Accounts)
├── aws-auth ConfigMap (eks-admin role mapping)
└── AWS Load Balancer Controller (Helm)
```

## 担当内容

- Terraform モジュール設計（vpc / eks / iam / helm）
- IRSA パターンによる最小権限IAMロール設計
- aws-auth ConfigMap による権限マッピング自動管理
- ALB Controller Helm チャート導入
- Kubernetes Deployment / Ingress マニフェスト作成

## 面接話術

> 「TerraformのAWS公式モジュールを活用してEKSクラスタを完全IaC化しました。  
> IRSAパターンでワーカーノードに直接IAM権限を付与せず、  
> Service Accountにロールをバインドする最小権限設計を実装しています。  
> aws-auth ConfigMapの管理もTerraformに組み込み、手動操作を排除しました。」

## 保留コードファイル一覧

| ファイル | 内容 |
|---|---|
| 01_eks.tf | EKSクラスタ・マネージドノードグループ定義 |
| 02_vpc.tf | VPC・サブネット・NATゲートウェイ定義 |
| 03_iam.tf | EKS管理用IAMロール・グループ・ポリシー |
| 04_deployment.yaml | Kubernetes Deployment マニフェスト |
| 05_ingress.yaml | NGINX Ingress マニフェスト |
