1. Instalar Nginx e UWSGI
2. Editar o arquivo de configuração do uwsgi e nginx: https://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html
3. Gerar o deploy do Angular
4. Gerar os estáticos do Django
5. Reiniciar o Nginx (se der problema na permissão ver esse link: https://unix.stackexchange.com/questions/218747/nginx-says-open-etc-nginx-conf-d-foo-conf-failed-13-permission-denied)
6. Iniciar o uwsgi: uwsgi --plugins http,python3 --socket :8001 --module lets.wsgi:application

ou

uwsgi --ini /etc/uwsgi/apps-enabled/letscode-backend.ini 

ou

./uwsgi --ini /usr/share/uwsgi/conf/default.ini --ini /etc/uwsgi/apps-enabled/letscode-backend.ini --daemonize /var/log/uwsgi/app/letscode-backend.log

7. Criar o service de execução do chat

Criar o arquivo
```html
[Unit]
Description=CSCL

[Service]
ExecStart=/home/lsoaresesilva/www/32bits-doutorado-server/src/app-s.js
Restart=always
User=nobody
Group=nogroup
Environment=PATH=/usr/bin:/usr/local/bin
Environment=NODE_ENV=production
WorkingDirectory=/home/lsoaresesilva/www/32bits-doutorado-server

[Install]
WantedBy=multi-user.target
```

Iniciar: sudo systemctl start app

8. Copiar as chaves SSH
9. Gerar certificado SSL

https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/