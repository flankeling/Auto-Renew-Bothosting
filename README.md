## 🚀 Bot-hosting 自动续期（GitHub Actions）

这是一个基于 GitHub Actions 的自动化脚本，用于定时登录自动续期 [Bot-hosting](https://bot-hosting.net) 服务。

⚠️ 有cf盾,太垃圾的机房节点可能过不了，建议用稍微干净点的节点,[B2proxy住宅代理](https://www.b2proxy.com/signup?code=0F5133)

━━━━━━━━━━━━━━━━━━━━━━

### 之前用Discord Token登录的方式仍然可用，Discord token有时会变化，用账号密码更稳定。

━━━━━━━━━━━━━━━━━━━━━━

### 🔐 Secrets 配置说明

| Secret 名称         | 是否必填 | 说明                                              |
|---------------------|----------|---------------------------------------------------|
| EMAIL              | ✅ 必填  | 登录和通知使用的Email,必须填写                          |
| PASSWORD           | ✅ 必填  | 登录密码,必填,在控制台右上角头像里去设置                 |
| TG_BOT_TOKEN       | ❌ 可选  | Telegram Bot Token（用于发送通知）                      |
| TG_CHAT_ID         | ❌ 可选  | Telegram Chat ID（接收通知的用户或群组 ID）              |
| HOMEIP_URL         | ✅ 必填  | 家宽节点列表地址（`IP:PORT proto CC purity=NN grade=X`）   |
| OVPN_URL           | ✅ 必填  | OpenVPN 基础配置地址（脚本会按候选节点替换 remote 与 proto）      |
| OVPN_USER          | ✅ 必填  | OpenVPN 认证用户名（脚本不内置默认值，缺失会直接报错）             |
| OVPN_PASS          | ✅ 必填  | OpenVPN 认证密码（脚本不内置默认值，缺失会直接报错）               |

> 凭据只放 Secrets，不要写进仓库文件或提交历史；公开仓库的 Actions 日志会自动脱敏密钥，脚本内也对出口 IP 做前三段脱敏。

━━━━━━━━━━━━━━━━━━━━━━

## 部署步骤
1：fork 本项目，在actions菜单允许工作流

2：在`setting`➡`secrets and variables`➡`Actions` 里添加上方必填的secrets

3：去actions菜单手动试运行工作流,根据自己的服务到期日期自行在[renew.yml](.github/workflows/renew.yml)里调整cron运行时间


## 注意事项
* 必填变量必须要填写
* 节点与协议由 `HOMEIP_URL` 列表动态选择：优先 TCP、同协议按纯净度(purity)降序、国家 JP>KR>TH>VN，逐个尝试直到连通
* 自动续期不代表可以无底线的薅羊毛,不建议多账号
* cron运行时间不一定准确,得根据实际到期时间修改,可在设置里暂停actions功能再开启

## ⚠️ 免责声明
* 本程序仅供学习了解, 非盈利目的，如转载须注明来源。
* 使用本程序必循遵守部署服务器所在地、所在国家和用户所在国家的法律法规, 程序作者不对使用者任何不当行为负责。
