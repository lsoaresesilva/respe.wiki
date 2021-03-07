1. Instalar Nginx e UWSGI
2. Editar o arquivo de configuração do uwsgi e nginx: https://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html
3. Gerar o deploy do Angular
4. Gerar os estáticos do Django
5. Reiniciar o Nginx (se der problema na permissão ver esse link: https://unix.stackexchange.com/questions/218747/nginx-says-open-etc-nginx-conf-d-foo-conf-failed-13-permission-denied)
6. Iniciar o uwsgi: uwsgi --plugins http,python3 --socket :8001 --module lets.wsgi:application

ou

uwsgi --ini /etc/uwsgi/apps-enabled/letscode-backend.ini 

7. Iniciar o chat: node src/app.js # Porta 3001
8. Iniciar o servidor cscl: node src/app-s.js # Porta 8080