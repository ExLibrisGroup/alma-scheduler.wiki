## Troubleshooting

### Service logs
To retrieve the logs from the service which runs on the AWS development account (exlibris-joshw), use [this tool](https://github.com/jorgebastida/awslogs):
```
$ awslogs get /aws/lambda/AlmaSchedulerService ALL --profile josh --aws-region eu-central-1 -s5d --timestamp --filter-pattern "ERROR"
```