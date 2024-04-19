You can explore the [public S3 bucket of MapLibre Native](https://maplibre-native.s3.eu-central-1.amazonaws.com/index.html).

We use it to store metrics such as size tests and render benchmark results.

To download files in bulk for analysis, you need to install the [aws-cli](https://github.com/aws/aws-cli).

Then, for example, to download _all_ render benchmarks for Android:

```
aws s3 sync s3://maplibre-native/android-benchmark-render android-render-benchmark-results
```