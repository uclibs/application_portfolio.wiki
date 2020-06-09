Deploy Process for AppPort

1.  Merge all feature branches into qa.
1.  QA/Test Deploy
1.  Merge qa into master.
1.  Production Deploy

''' <server.uc.edu>
	/opt/webapps
	bin/bundle exec rails console production
	bin/bundle exec pumactl stop
	bin/bundle exec pumactl -d


<localhost>
	cap qa deploy
        cap production deploy '''