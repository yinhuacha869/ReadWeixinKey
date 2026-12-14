# ReadWeixinKey

从微信4.x 进程中获取数据库密钥/图片密钥/表情密钥，确保微信已登录，非HOOK方式，微信登录后可以在任何时机获取

![图片](https://github.com/yinhuacha869/ReadWeixinKey/blob/main/out_img.png)

## 输出字段

| 字段 | 说明 |
|:--|:--|
| WxId | 登录账号的微信 ID(wxid) |
| Number | 微信号 |
| Name | 昵称 |
| DataDir | 该账号的数据根目录,数据库、图片、表情缓存都在这个目录下 |
| ImageXorKey | 图片异或密钥,十六进制与十进制各显示一次 |
| ImageAesKey | 图片 AES 密钥,16 个字符 |
| DbKey | 数据库密钥,64 位小写十六进制 |
| EmoticonAesKey | 表情 AES 密钥,32 位小写十六进制 |

空值显示 `(空)`,没有读到的密钥显示 `(未获取到)`。

## 四个密钥

### DbKey

- 是什么:32 字节原始密钥的 64 位十六进制表示,是微信 4.x 本地 SQLite 数据库的 SQLCipher 密钥,每个账号一把。
- 用在哪:`DataDir\db_storage\` 下的数据库,例如 `DataDir\db_storage\message\*.db`。
- 怎么用:用支持 SQLCipher 的 SQLite 库打开数据库,把 DbKey 按原始密钥(十六进制密钥)直接传入,不做口令派生,密码参数取 SQLCipher 4 的默认值。建议先把数据库文件复制出来,再以只读方式打开。多开时每个账号的数据库必须使用该账号自己的 DbKey 和 DataDir,不能混用。

### ImageXorKey

- 是什么:1 字节密钥,取 Uin 的低 8 位,用于图片文件的异或段。
- 用在哪:`DataDir\msg\attach\...\Img\*.dat`。
- 怎么用:新格式 `.dat` 的文件头共 15 字节(前 6 字节为格式标记,其后两个 4 字节整数分别记录 AES 段长度与异或段长度);文件末尾长度为"异或段长度"的那一段,逐字节与 ImageXorKey 异或即还原。旧格式没有文件头,整个文件逐字节与同一个字节异或,该字节可由 JPG、PNG、GIF、BMP 的已知文件头反推得到。

### ImageAesKey

- 是什么:16 个 ASCII 字符,即 16 字节 AES 密钥。
- 用在哪:新格式 `.dat` 的前段密文。
- 怎么用:跳过 15 字节文件头,取长度为头部 `aes_size`(按 16 字节对齐)的一段,用 ImageAesKey 做 AES-128-ECB 解密并去掉填充;随后一段是明文;末尾异或段用 ImageXorKey 还原。三段按顺序拼接即完整图片。文件头标记为 `V1` 的子格式不使用账号密钥,而用固定密钥 `cfcd208495d565ef`。拼接结果如果以 `wxgf` 开头,说明是微信自有图片格式,还需要再做一次 wxgf 解码。

### EmoticonAesKey

- 是什么:16 字节密钥的 32 位十六进制表示,是账号级表情解密密钥。
- 用在哪:`DataDir\cache\{yyyy-MM}\Emoticon\` 与 `DataDir\business\emoticon\Persist\`。
- 怎么用:每个文件整体做 AES-128-CBC 解密,IV 取密钥本身,解密后去掉 PKCS#7 填充,得到 GIF、PNG、JPEG、WebP、BMP 或 `wxgf`(wxgf 还需要再做一次解码)。缓存文件名通常是明文的 MD5,可用来校验密钥是否正确。

## 安全提醒

密钥与数据目录在一起,就等于这台电脑上该账号的聊天记录可以被完整读取;请勿外泄本工具的输出(尤其是 DbKey、ImageAesKey、EmoticonAesKey)、数据目录和密钥,也不要发布到公开渠道。
