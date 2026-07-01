# t10-photos

Slack SCIM プロフィール写真の公開ホスティング用。
Slack が anonymous に画像 URL を fetch するため public にしている。

## 使い方

`photos/<key>.jpg` を配置して push すると、以下の raw URL で参照できる:

```
https://raw.githubusercontent.com/mnakamura-sfemu/t10-photos/main/photos/<key>.jpg
```

これを Slack SCIM の `photos[].value` に指定する。
