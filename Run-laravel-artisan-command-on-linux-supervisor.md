You can navigate to supervisor.ini like this (for example CentOs7):
# cd /etc/supervisord.d
and open .ini file like this :
# nano supervisor.ini

then for running only one command your .ini file is going to be like this:

[program:myappName-laravel-worker]
command=php /PathToYourLaravelAppRoot/artisan queue:work --timeout=120 --memory=64
process_name=%(program_name)s_%(process_num)02d
numprocs=4
autostart=true
autorestart=true
startsecs=1
startretries=3
user=root
redirect_stderr=true
stdout_logfile= /PathToYourLaravelAppRoot/q_log/queue.log

if you want to run 2 or more artisan commands you can have a file like this :

[program:myappName-laravel-worker]
command=php /PathToYourLaravelAppRoot/artisan queue:work --timeout=120 --memory=64
process_name=%(program_name)s_%(process_num)02d
numprocs=4
autostart=true
autorestart=true
startsecs=1
startretries=3
user=root
redirect_stderr=true
stdout_logfile= /PathToYourLaravelAppRoot/q_log/queue.log

[program:myappNameScond-laravel-worker]
command=php /PathToYourLaravelAppRoot-Second/artisan queue:work --timeout=120 --memory=32
process_name=%(program_name)s_%(process_num)02d
numprocs=8
autostart=true
autorestart=true
startsecs=1
startretries=3
user=root
redirect_stderr=true
stdout_logfile= /PathToYourLaravelAppRoot-Second/q_log/queue.log

note : 
memory is in MB.
numprocs is the number of listeners that do your command.





