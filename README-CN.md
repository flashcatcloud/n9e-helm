# Helm Chart for Nightingale

中文 | [English](README.md)

## 简介

本 Chart 用于在 Kubernetes 上安装[夜莺](https://github.com/ccfos/nightingale)。
夜莺功能相关的问题可到[夜莺主仓库](https://github.com/ccfos/nightingale/issues)反馈。


## 前置依赖

- Kubernetes cluster 1.20+
- Helm v3.2.0+

##  安装

### 获取 repo

```bash
helm repo add flashcatcloud https://flashcatcloud.github.io/n9e-helm
helm repo update
helm search repo flashcatcloud/nightingale --versions
```

[Helm 索引](https://flashcatcloud.github.io/n9e-helm/index.yaml)列出了已发布的 Chart 版本和对应的夜莺版本。

需要查看或修改 Chart 时，可以下载源码：

```bash
git clone https://github.com/flashcatcloud/n9e-helm.git
```

### 配置 Chart

用 `helm show values flashcatcloud/nightingale --version <chart-version>` 查看指定版本的内置服务和存储默认值。安装时可用 `--set` 或 `-f` 传入自定义配置。

#### 配置暴露夜莺服务的方式

- **Ingress**: k8s集群中必须已经安装了ingress controller
- **ClusterIP**: 通过集群的内部 cluster ip 暴露服务，选择该值时服务只能够在集群内部访问。
- **NodePort**: 通过每个节点上的 IP 和静态端口（NodePort）暴露服务。在集群外通过`NodeIP:NodePort` 访问夜莺服务。
- **LoadBalancer**: 使用云提供商的负载均衡器向外部暴露服务。

#### 配置夜莺服务使用TLS

- **enabled**: 是否使用tls方式。如果`expose.type` 为 `ingress` 并且 `enabled`为`false`时，记得删除expose.ingress.annotations中的ssl-redirect annotations。
- **certSource**: TLS证书来源。 可选项为`auto`, `secret`, `none`。
    - auto: 自动生成TLS证书。
        - commonName: 用于生成证书的CN, 如果`expose.type` 不是 `ingress`, 此项必须填写。
    - secret: 从特定的secret中读取证书信息。TLS证书可以手动生成，或通过cert manager生成。
        - secretName: secret的名字，必须包含以下两个key的内容
            - tls.crt: 证书内容
            - tls.key: 私钥内容
    - none: 不使用TLS证书(ingress模式)。 **如果** ingress controller配置了默认的TLS证书, 使用此选项。

#### 配置external URL

external URL主要用于访问夜莺web服务

格式: `protocol://domain[:port]`。 通常:

- 如果通过 `Ingress` 暴露服务, `domain` 应该配置为 `expose.ingress.hosts.web`
- 如果通过 `ClusterIP` 暴露服务, `domain` 应该配置为 `expose.clusterIP.name`
- 如果通过 `NodePort` 暴露服务, `domain` 应该配置为 k8s 集群内node的IP 
- 如果通过 `LoadBalancer` 暴露服务, `domain` 应该配置为从云提供商那里获取到的域名的CNAME(自有域名作为提供商域名的cname)

> 注意:

1. 如果夜莺部署在proxy之后，那 `domain` 设置为proxy的URL
2. 夜莺web服务的初始用户名为 `root`，初始密码为 `root.2020`

#### 配置持久化存储

- **Disable**: 关闭持久存储，pod生命周期结束后，数据消失。
- **Persistent Volume Claim(default)**:  需要设置`StorageClass`以便k8s提供动态卷支持。 如果已有持久卷, 就配置到 `existingClaim`


### 安装 Chart

以下命令以 `nightingale` 为 release 名称安装最新稳定版。

```bash
helm install nightingale flashcatcloud/nightingale -n n9e --create-namespace
```

需要固定版本时，用 `--version <chart-version>` 指定搜索结果中的 Chart 版本。从本地源码安装时，可使用 `./n9e-helm` 作为 Chart 路径。

## 发布 Chart

Chart 版本以根目录 `Chart.yaml` 为准。`version` 必须高于已发布的 Chart 版本；`appVersion` 描述 `values.yaml` 中默认使用的夜莺镜像版本。

更新并验证 Chart、合并修改后，推送与 `version` 对应的 tag（例如 `v9.4.0`）。发布工作流会打包根目录 Chart、创建 GitHub Release、更新已有的 `gh-pages/index.yaml`、触发 GitHub Pages 重新构建，并发布到 `oci://ghcr.io/flashcatcloud/charts/nightingale`。

发布后验证：

```bash
helm repo update
helm search repo flashcatcloud/nightingale --versions
helm pull flashcatcloud/nightingale --version 9.4.0
```

## 卸载

卸载/删除 `nightingale`:
```
helm uninstall  nightingale -n n9e
```

## 参与贡献
- 请首先在[issue列表](https://github.com/flashcatcloud/n9e-helm/issues)中创建一个issue
- 如有必要, 请联系项目维护者/负责人进一步讨论
- 请遵循[chart 模板开发规范](https://helm.sh/zh/docs/chart_template_guide/)
