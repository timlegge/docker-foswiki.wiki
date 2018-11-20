Welcome to the docker-foswiki wiki!

Solr Notes
1. sudo chown -R 8983:8983 /var/lib/docker/volumes/foswiki_www/_data/solr/configsets
1. sudo docker run --rm --name my_solr -d -P -p 8983:8983 -t solr:5
1. sudo docker exec -it -u solr my_solr mkdir /opt/solr/server/solr/solr_foswiki
1. sudo docker stop my_solr
1. sudo docker run --rm --name my_solr -d -P -v solr_logs:/opt/solr/server/logs:z -v solr_configsets:/opt/solr/server/solr/configsets:z -v solr_foswiki:/opt/solr/server/solr/solr_foswiki:z -v foswiki_www:/var/www/foswiki:z -e GC_LOG_OPTS='' -e SOLR_LOG_LEVEL='WARN' -p 8983:8983 -t solr:5
1. sudo chown -R 8983:8983 /var/lib/docker/volumes/solr_foswiki
1. sudo docker exec -it -u solr my_solr cp -r /var/www/foswiki/solr/cores /opt/solr/server/solr/solr_foswiki/
1. sudo docker exec -it -u solr my_solr ln -s /var/www/foswiki/solr/configsets/foswiki_configs /opt/solr/server/solr/configsets
1. sudo docker stop my_solr
1. sudo docker run --rm --name my_solr -d -P -v solr_logs:/opt/solr/server/logs:z -v solr_configsets:/opt/solr/server/solr/configsets:z -v solr_foswiki:/opt/solr/server/solr/solr_foswiki:z -v foswiki_www:/var/www/foswiki:z -e GC_LOG_OPTS='' -e SOLR_LOG_LEVEL='WARN' -p 8983:8983 -t solr:5
