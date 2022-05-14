1. Instalar Nginx;
2. Compilar o Python 3.9 com suporte shared libraries (https://www.edivaldobrito.com.br/como-instalar-o-python-3-9-no-linux-compilando-o-codigo-fonte/);
3. Compilar o UWSGI;
4. Compilar o plugin http e python39 para o UWSGI;
5. Editar o arquivo de configuração do uwsgi e nginx: https://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html
6. Gerar o deploy do Angular com o script (deploy.sh)
7. Gerar os estáticos do Django
8. Reiniciar o Nginx (se der problema na permissão ver esse link: https://unix.stackexchange.com/questions/218747/nginx-says-open-etc-nginx-conf-d-foo-conf-failed-13-permission-denied)
9. Iniciar o uwsgi: uwsgi --plugins http,python3 --socket :8001 --module lets.wsgi:application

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