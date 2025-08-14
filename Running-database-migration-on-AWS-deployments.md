## From the bastion server on staging: 

```
docker run --rm -e YII_PATH=/var/www/vendor/yiisoft/yii -v /home/centos/:/var/www/protected/runtime registry.gitlab.com/gigascience/upstream/gigadb-website/production_app:staging ./protected/yiic migrate --migrationPath=application.migrations.schema --interactive=0
```

For live, replace staging with live.

## On developer forks:

```
docker run --rm -e YII_PATH=/var/www/vendor/yiisoft/yii -v /home/ec2-user:/var/www/protected/runtime registry.gitlab.com/gigascience/forks/\<your fork name/>/production_app:staging ./protected/yiic migrate --migrationPath=application.migrations.schema --interactive=0
```