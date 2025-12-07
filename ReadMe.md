S3にHTMLファイルをアップロードする
```
aws s3 cp index.html s3://csv-upload-test-web-390902696236-ap-northeast-3/index.html   --region ap-northeast-3
```

CloudFrontの、index.html だけ無効化するコマンド
```bash
aws cloudfront create-invalidation \
  --distribution-id ECDELOMPG9LVD \
  --paths "/index.html"
```

全部まとめて無効化したい場合
```
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```