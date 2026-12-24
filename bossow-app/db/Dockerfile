FROM mysql:8.0

# Imagens lidas pelo migrate.sql via LOAD_FILE
COPY images /var/lib/mysql-files
COPY db/*.sql /docker-entrypoint-initdb.d/
