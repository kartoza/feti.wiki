# ElasticSearch

We set up ElasticSearch as a docker container in the [docker-compose.yml](https://github.com/kartoza/feti/blob/master/deployment/docker-compose.yml) configuration. Elastic search will be active at [ElasticSearch local](http://localhost:9200/). The docker container came from [official ElasticSearch repo](https://registry.hub.docker.com/_/elasticsearch/). So we don't have to setup anything at this point

# Haystack

The following dependencies must be met:

* django-haystack (the core haystack package)
* elasticsearch (the ElasticSearch-python binding/wrapper for manage.py)

Integration instruction can be found in [Haystack's Getting Started](http://django-haystack.readthedocs.org/en/latest/#getting-started).

After you set up the site by running:

`make run`

You can do haystack management via command line:

`make rebuildindex`

to rebuild index from scratch discarding current index and

`make updateindex`

to update your index.
Make sure you already updated your models and do migrations.
We will need to setup for update index command to occur at regular interval using cron job.

# Notes

1. Raven is in conflict with haystack. Description can be found at this issue [here](https://github.com/getsentry/raven-python/issues/594). We fix this by applying patches in the raven installed at uwsgi target. Check the [production dockerfile](https://github.com/kartoza/feti/blob/master/deployment/docker-prod/Dockerfile) for more info.
2. New index class requires server restart.