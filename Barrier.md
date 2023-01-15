Easiest way ist to disable ssl in client and server and disable client cert.
Then make sure the desktop has the correct name in the server from the client.

## With SSL


mkdir /usr/local/ssl/

ln -s /etc/ssl/openssl.cnf /usr/local/ssl/openssl.cnf

Server:

cd .local/share/barrier/SSL/

mkdir Fingerprints

openssl req -x509 -nodes -days 365 -subj //CN=Barrier -newkey rsa:4096 -keyout Barrier.pem -out Barrier.pem

openssl x509 -fingerprint -sha1 -noout -in Barrier.pem | cut -d'=' -f2 > Fingerprints\Local.txt

