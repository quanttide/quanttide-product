# quanttide-product 状态报告

> 更新日期：2026-12-06
> 最新主仓库 commit：见 `git log -1`

## apps/ — 应用

| 子模块 | 版本 | commit |
|--------|------|--------|
| `qtcloud-product` | 0.1.0-beta.7 | 4f4f0f5 |

## data/ — 陈述性记忆

| 子模块 | 版本 | commit |
|--------|------|--------|
| `archive` | heads/main | 5efc82d |
| `brochure` | heads/main | 5115399 |
| `context` | heads/main | 8375eec |
| `insight` | heads/main | 590fb77 |
| `intention` | heads/main | cbfe4da |
| `journal` | heads/main | c837bfc |
| `profile` | heads/main | 2e60989 |
| `report` | heads/main | 204b65e |
| `roadmap` | heads/main | 37b3c1c |

## docs/ — 程序性记忆

| 子模块 | 版本 | commit |
|--------|------|--------|
| `bylaw` | heads/main | d222b0b |
| `essay` | heads/main | 730fd46 |
| `gallery` | heads/main | 6af66b0 |
| `handbook` | heads/main | 13b9d7f |
| `specification` | heads/main | 5840468 |
| `tutorial` | heads/main | 02b8760 |

## examples/ — 实验室

| 子模块 | 版本 | commit |
|--------|------|--------|
| `quanttide-product-lab` | remotes/origin/HEAD | bbc1ba1 |

## packages/ — 工具包

| 子模块 | 版本 | commit |
|--------|------|--------|
| `default` | heads/main | ce2a0d1 |

## 部署

| 项 | 值 |
|----|----|
| 官网 | https://product.cloud.quanttide.com（`qtcloud-product-site` 桶） |
| 工作台 | https://studio.product.cloud.quanttide.com（`qtcloud-product-studio` 桶） |
| 小程序 | https://lite.product.cloud.quanttide.com（`qtcloud-product-lite` 桶） |
| 服务端 | https://qtclouduct-prod-bongtrosfa.cn-hangzhou.fcapp.run（FC 3.0 custom-container，`qtcloud-product-prod`） |
| 部署链路 | `<scope>/*` tag → GitHub Actions → `ossutil` 上传 OSS → 刷新阿里云 CDN |
| IaC | `apps/qtcloud-product/manifests/terraform`（OSS 桶 + CDN + DNS，状态存 OSS `quanttide-product/terraform.tfstate`） |
| 证书 | acme.sh 签发，每站单域名证书（DNS-01，自动续期 + CDN reload） |
| 未部署 | 命令行（`src/cli`，未发 crates.io；`release` 五命令仍是空壳） |
