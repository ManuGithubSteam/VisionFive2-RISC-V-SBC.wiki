
mkdir /usr/local/ssl/
ln -s /etc/ssl/openssl.cnf /usr/local/ssl/openssl.cnf
cd .local/share/barrier/SSL/
openssl req -x509 -nodes -days 365 -subj //CN=Barrier -newkey rsa:4096 -keyout Barrier.pem -out Barrier.pem
