## Ambiente de testes

Documento que descreve a criação de um ambiente de testes para realização do upgrade de versão do PostgreSQL 9.2.24 > 13.4.

Os passos a seguir descrevem da instalação e configuração do ambiente de testes, incluindo a replicação de dados master > slave e também o upgrade de versão em ambas as instâncias.

Para os testes foram utilizadas duas VMs iguais, simulando um ambiente com uma quantidade pequena de dados reais.

### Configurações iniciais no SO

* fixar configuração na interface de rede no SO
* criar árvore de diretórios como root
* criar usuário e grupo postgres
* setar permissoes da pasta para usuário e group postgres
* criar chaves ssh para acesso mútuo entre os servidores master e slave
* ajustes no SO
* setar as variáveis

### Variáveis de ambiente

Adicionar as variáveis de ambiente no arquivo /etc/profile.d/postgres.sh ou ~/.bashrc
```
 export PGVERSION=9.2
 export PGBASE=/data/PostgreSQL/$PGVERSION
 export PGDATA=$PGBASE/data
 export PGBIN=$PGBASE/bin
 export PGUSER=postgres
 export PGDATABASE=postgres
 export PGLOCALEDIR=$PGBASE/share/postgresql
 export LD_LIBRARY_PATH=$PGBASE/lib
 export C_INCLUDE_PATH=$PGBASE/include
 export PATH=$PATH:$PGBASE/bin
```

Caso haja mudança de versão basta alterar a primeira variável `PGVERSION`


### Download e instalação 

```
 curl -O https://ftp.postgresql.org/pub/source/v9.2.24/postgresql-9.2.24.tar.bz2
 tar jxf postgresql-9.2.24.tar.bz2
 cd postgresql-9.2.24
 ./configure --prefix=$PGBASE
 make -j 8
 make install
```

### Criação do cluster

9.2:
 `initdb -U postgres --pgdata=$PGDATA --xlogdir=$PGDATA/xlog --pwprompt`

### Configuração inicial (testes)

```
 cd $PGDATA
 git clone https://github.com/carlosadean/pgdbaconf.git OU curl -O https://github.com/carlosadean/pgdbaconf/archive/master.zip
 cp postgresql.conf postgresql.conf-original patch postgresql.conf < pgdbaconf/postgresql-9.2.conf-WebApp.patch   # add the correct IP in the listen_addresses parameter
 rm -rf pgdbaconf
```
###Inicialização do sgbd  (master) 

'''OBS:''' caso esteja realizando a instalação do slave, você NÃO deve inicializá-lo. 
'''utilize o systemctl para administrar o serviço no SO.'''

Veja isso antes https://github.com/carlosadean/pgupgradeplan/wiki#configura%C3%A7%C3%A3o-no-slave

Before start make sure to add the correct IP in the listen_addresses parameter

 `pg_ctl start`

### Automatizando o gerenciamento do start/stop/restart com o systemd 

1. Criar arquivo /usr/lib/systemd/system/pg@.service com o seguinte conteúdo:
2. Criar o arquivo de definição /etc/pg.prod 
3. Atualizar o 'banco de dados' do systemd
4. Adicionar o serviço no boot e inicializar.

'''Criando o arquivo pg@.service'''
```
 [Install]
 WantedBy=multi-user.target
 
 [Unit]
 Description=run PostgreSQL instance %I
 After=network.target
 
 [Service]
 User=postgres
 Group=postgres
 TimeoutSec=120
 Type=forking
 
 EnvironmentFile=/etc/pg.%I
 SyslogIdentifier=postgres-%I 
 
 ExecStart=/data/PostgreSQL/9.3/bin/pg_ctl -s -D ${PGDATA} start -w -t 120
 ExecReload=/data/PostgreSQL/9.3/bin/pg_ctl -s -D ${PGDATA} reload
 ExecStop=/data/PostgreSQL/9.3/bin/pg_ctl -s -D ${PGDATA} stop -m fast
 
 OOMScoreAdjust=-200
 
 [Install]
 WantedBy=multi-user.target
```

'''2. Criar o arquivo de definição /etc/pg.prod/dev'''

'''Criar o arquivo /etc/pg.prod'''
```
 PGPORT=5432
 PGVERSION=9.2
 PGBASE=/data/PostgreSQL/9.2
 PGLIB=/data/PostgreSQL/9.2/lib
 PGBIN=/data/PostgreSQL/9.2/bin
 PGDATA=/data/PostgreSQL/9.2/data
 PGLOCALEDIR=/data/PostgreSQL/9.2/share/postgresql
 PGUSER=postgres
 PGDATABASE=postgres
 LD_LIBRARY_PATH=/data/PostgreSQL/9.2/lib
 C_INCLUDE_PATH=/data/PostgreSQL/9.2/include
 PATH=$PATH:/data/PostgreSQL/9.2/bin
```

OBS: Note que é possível criar outra instância local, basta apontar outra localidade e porta, ver exemplo abaixo:

'''Criar o arquivo /etc/pg.dev'''
```
 PGPORT=5440
 PGLIB=/data/PostgreSQL/9.3/lib
 PGUSER=postgres
 PGDATABASE=postgres
 PGBASE=/data/PostgreSQL/9.3
 PGLOCALEDIR=/data/PostgreSQL/9.3/share/locale
 PGDATA=/data/PostgreSQL/9.3/devdata 
 PGBIN=/data/PostgreSQL/9.3/bin
```

3. Atualizar o 'banco de dados' do systemd e ativação do serviço no boot:
```
 $ systemctl --system daemon-reload
 $ systemctl enable pg@prod.service
```

4. Adicionar o serviço no boot e inicializar:

` $ sudo systemctl start pg@prod.service`
OU
 `$ sudo systemctl start pg@dev.service`

#### Adicionando permissao ao usuario postgres para iniciar/parar o serviço via systemctl 
Criar o arquivo /etc/sudoers.d/postgres com o seguinte conteúdo

 `postgres ALL=(root) NOPASSWD: /usr/bin/systemctl stop pg@prod, /usr/bin/systemctl start pg@prod, /usr/bin/systemctl restart pg@prod, /usr/bin/systemctl status pg@prod`

### Download e instalação dos módulos 

#### q3c 

'''OBS:''' 
''durante o upgrade é preciso setar os binários do novo cluster à frente do antigo na variável PATH.
```
 export PATH=$PGBASE_NEW/bin:$PATH

 cd $PGBASE/src
 curl -O https://codeload.github.com/segasai/q3c/zip/master
 mv master q3c.zip
 unzip q3c.zip
 cd q3c-master
 make && make install 
```
Não executar o comando abaixo se tratar de upgrade! As funções serão replicadas automaticamente.

 `psql -c "CREATE EXTENSION q3c;"`

#### pg_healpix 
Em caso de instalação em nova versão esteja certo de que tudo esteja nas variáveis de ambiente.
```
 cd $PGBASE/src
 curl -O https://codeload.github.com/segasai/pg_healpix/zip/master
 mv -v master pg_healpix.zip
 unzip pg_healpix.zip
 cd pg_healpix-master/
 make && make install
 psql -c "CREATE EXTENSION pg_healpix;"
```

'''OBS:'''
''essa última etapa não se aplica no slave, já que ele recebe essas funções do master e não permite escrita direta''

#### pg_sphere  
```
 cd $PGBASE/src
 curl -O https://codeload.github.com/pgsphere/pgsphere/zip/master
 mv -v master pg_sphere.zip
 unzip pg_sphere.zip
 cd pgsphere-master
 gmake USE_PGXS=1 PG_CONFIG=$PGBASE/bin/pg_config
 gmake USE_PGXS=1 PG_CONFIG=$PGBASE/bin/pg_config install
 psql -c "CREATE EXTENSION pg_sphere;" <database>
```
#### oracle_fdw =
```
 curl -O https://codeload.github.com/laurenz/oracle_fdw/zip/master
 mv master oracle_fdw.zip
 unzip oracle_fdw.zip
 cd oracle_fdw-master/
 make
 make install
```
OBS: o módulo oracle_fdw requer o pacote cx_oracle-5.1.1-2 para compilar
basta instalar com o eups.

##### instalando o cx_oracle com EUPS 

Assumindo que o EUPS já está instalado...
```
 source ~/eups/linea_eups_setup.sh
 eups distrib install -v cx_oracle 5.1.1+2
 setup -v oracleclient
```

#### Testando os módulos 

Se se tratar de slave, favor pular PARA a etapa "configuração no slave"

Baixar os datasets de exemplo, importá-los e efetuar testes.
```
 cd $PGDATA
 git clone https://github.com/carlosadean/pgdbadata.git
 cd pgdbadata
 tar jxf micecat_v2_0.bz2
 tar jxf world.bz2
 psql -c "\i micecat_v2_0/small/micecat_v2_0_small200k.sql"
 psql -c "\i world/world.sql"
 cd .. && rm -rf pgdbadata
```
'''q3c:'''
 `psql -c "CREATE INDEX ON micecat_v2_0 (q3c_ang2ipix(ra_gal, dec_gal));"`
 `psql -c "CLUSTER micecat_v2_0_q3c_ang2ipix_idx ON micecat_v2_0;"`
 `psql -c "ANALYZE micecat_v2_0;"`

Efetuando uma consulta usando os índices espaciais

 `psql -c "SELECT * FROM micecat_v2_0 WHERE q3c_radial_query(ra_gal, dec_gal, 0.44, 0.54, 0.1);" `

'''pg_healpix:'''

 `psql -c "SELECT healpix_ang2ipix_nest(1024, ra_gal, dec_gal) as pixel, ra_gal, dec_gal FROM micecat_v2_0 LIMIT 10;"`

## Replicação 

### Configuração no master 

Com o master sendo executado
 `psql -c "CREATE ROLE replicador REPLICATION LOGIN CONNECTION LIMIT 1 ENCRYPTED PASSWORD 'rep@123';"`

Adicionar entrada no arquivo pg_hba.conf, o IP deve ser o IP do slave.
```
 cd $PGDATA
 cp pg_hba.conf pg_hba.conf-`date +%Y%m%d`
 echo "host    replication     replicador       10.0.10.41/32          md5" >> pg_hba.conf
 pg_ctl restart
```
'''OBS:''' 
''configurações de replicação no arquivo postgresql.conf já estão em https://github.com/carlosadean/pgdbaconf/blob/master/postgresql-9.2.conf-WebApp.patch'' 
```
 cd $PGDATA
 curl -O https://raw.githubusercontent.com/carlosadean/pgdbaconf/master/postgresql-9.2.conf-WebApp.patch
 cp postgresql.conf postgresql.conf.original
 patch postgresql.conf < pgdbaconf/postgresql-9.2.conf-WebApp.patch
```
### Configuração no slave =

Antes de continuar faça o procediment de instalação, configuração e criação iniciando em "download e instalação".

'''Com o slave parado''' edite o arquivo pg_hba.conf, postgresql.conf e crie o arquivo recovery.conf
```
 pg_ctl stop
 cd $PGDATA
 cp pg_hba.conf pg_hba.conf-`date +%Y%m%d`
 echo "host    replication     replicador        10.0.10.40/32          md5" >> pg_hba.conf
```
'''Configuração do postgresql.conf'''

'''OBS:'''
''configurações de replicação no arquivo postgresql.conf já estão em https://github.com/carlosadean/pgdbaconf/blob/master/postgresql-9.2.conf-WebApp.patch''

Criação do recovery.conf em $PGDATA do slave

 `cd $PGDATA`

Use o vim ou outro editor para criar o arquivo recovery.conf com o conteúdo abaixo.
```
 standby_mode = 'on'
 primary_conninfo = 'host=master.example.com port=5432 user=replicador password=rep@123'
 trigger_file = '/tmp/pg_failover.trigger'
```
### Replicação inicial com rsync

A cópia é feita 'a quente', ou seja, com o master sendo executado e o slave parado. Efetue a replicação inicial com os comandos abaixo a partir do master.
```
 psql -c "SELECT pg_start_backup('initial_backup');"
 rsync -cva --inplace --exclude=pg_hba.conf* --exclude=postgresql.pid --exclude=postgresql.conf* --exclude=postmaster.opts --exclude=postmaster.pid --exclude=*pg_xlog* $PGDATA slave:$PGBASE/
 psql -c "SELECT pg_stop_backup();"
```
### Start do slave

Para fazer valer as configurações de replicação realizadas inicie o '''slave'''.

 `pg_ctl start`

### Checando se a replicação está funcionando 

Bassta seguir a etapa X criando as tabelas no master e verificando se foram replicadas no slave

No slave execute o comando abaixo e vá no master crie ou exclua alguma tabela e veja se é realizada a replicação no slave.
```
 watch -d -n 2 'psql -c "\dt"'
 CREATE TABLE teste AS (SELECT * FROM micecat_v2_0 LIMIT 1000);
```
### Importantes considerações sobre a replicação

 * O slave funciona em modo somente-leitura, ou seja, permite queries de consulta;
 * Há um atraso na replicação, portanto, grandes volumes de dados ingeridos no master podem não aparecer de pronto no slave;
 * Na hora de iniciar/parar a sequência deve ser: stop: Master->Slave, start: Slave->Master - isso evita que o slave fique desatualizado com relação ao master;
 * Em caso de problemas de sincronia, refaça a partir da etapa "replicação inicial com rsync";
 * Para tornar o Slave em Master basta remover o arquivo /tmp/pg_failover.trigger, automaticamente ele habilita o modo leitura-escrita;

## Upgrade de versão

'''Considerações antes de iniciar:'''

'''Por que realizar o upgrade?'''

* A atual versão 9.2.24 não é mais suportada desde Nov/2017. Além disso, importantes melhorias de performance estão disponíveis nas versão mais atuais tal como indexação e consultas em paralelas, views materializadas (materialized views), dump em paralelo, replicação lógica, etc.

'''A nova versão 13.4 a ser instalada funciona com as aplicações atuais?'''
* Sim. Nos testes que realizei utilizando a mesma versão de python e suas bibliotecas não encontrei problemas de conexão

'''Algum impacto no funcionamento dos sistemas?'''
* Não.

'''Os módulos utilizados funcionam com a nova versão? (e.g: q3c, pg_healpix, etc)'''
* Sim. Tanto o q3c quanto o pg_healpix e o pg_sphere funcionam na mais nova versão 13.4, segundo seus desenvolvedores.

'''Precisa de uma parada para realizar o upgrade?'''
* É necessária uma janela de 12hs para o banco de catálogos e banco administrativo

'''É possível voltar a usar a versão anterior em caso de problemas?'''
* Sim, mas é preciso um backup completo da instalação anterior incluindo o diretório *data*. '''Sendo este último o mais importante.'''

* O backup do banco de catálogos demanda de 4-6hs e do banco administrativo de apenas 1h.

'''Considerar o espaço em disco necessário para realizar o upgrade. Por quê?'''

* atualmente o banco de catálogos ocupa 15TB dos 23TB disponíveis, seria razoável efetuar uma limpeza antes para evitar perda de tempo no upgrade;
* usando o parâmetro --link do comando pg_upgrade a base antiga não pode ser removida, pois são criados links entre a antiga e a nova, já que não há espaço suficiente para recriar o data do zero;
* ainda falando sobre o --link, em testes o novo 'data' linkado ocupará mais 43% de disco, ou seja

### Variáveis de ambiente para nova instalação =
 ```
 export PGBASE_NEW=/data/PostgreSQL/13.4
 export PGDATA_NEW=/data/PostgreSQL/13.4/data
 export PATH=$PGBASE_NEW/bin:$PATH
 export LD_LIBRARY_PATH=$PGBASE_NEW/lib:$LD_LIBRARY_PATH
 ```
### Criar diretórios necessários 
```
 mkdir -p $PGBASE_NEW
 mkdir -p $PGBASE_NEW/src
 mkdir -p $PGDATA_NEW
 cd $PGBASE_NEW/src
```
### Pare o banco de dados em ambos 

Antes de realizar o upgrade pare o banco de dados no master e no slave, sempre na sequência Master -> Slave. (para iniciar é o inverso Slave -> Master)

### Download e instalação da nova versão

Neste caso estou usando a versão 13.4
```
 curl -O https://ftp.postgresql.org/pub/source/v13.4/postgresql-13.4.tar.bz2
 tar jxf postgresql-13.4.tar.bz2
 cd postgresql-13.4
 ./configure --prefix=$PGBASE_NEW --with-python --with-openssl --with-pam --with-ldap --with-systemd 
 make
 make all
 make world
 make install
 make install-docs
 make install-world
```
### Adicionar o lib da nova instalação no 'library path' 

 `export LD_LIBRARY_PATH=$PGBASE_NEW/lib:$LD_LIBRARY_PATH`

### Adicionar a documentação man 

 `export MANPATH=$PGBASE_NEW/share/man:$MANPATH`

### Inicializar o novo cluster (não fazer no caso do slave) 

Tenha certeza de que o antigo NÃO está sendo executado, ou está em porta diferente!
É opcional e pode pular para a instalação dos módulos externos.

 `$PGBASE_NEW/bin/initdb --locale=en_US.UTF-8 -U postgres --pgdata=$PGDATA_NEW --pwprompt`
 
### Download e instalação dos módulos externos 

É preciso instalar no novo cluster todos os módulos externos existentes no antigo cluster, sem isso ocorre erro no upgrade.

'''NÃO''' criar os schemas das extensões, exemplo: "CREATE EXTENSION q3c;", isso será trazido da instalação antigo pelo pg_upgrade.

Como estamos usando um local diferente do padrão e os scripts instaladores dos módulos utiliza o pg_config, então é recomendável adicionar os novos binários no PATH.

 `export PATH=$PGBASE_NEW/bin:$PATH`

* q3c
* pg_healpix
* pg_sphere
* oracle_fdw
 
OBS: 
 - o módulo oracle_fdw precisa da biblioteca oracleclient-11.2.0.3.0+1
   que pode ser instalado com o EUPS e que deve estar SETADA antes de iniciar
   o processo de upgrade.

### Realizando o upgrade (NÃO se aplica ao slave, a este somente o 'rsync macetoso')

Pare as instâncias caso estejam sendo executadas.

 `pg_ctl stop`
Ou 
 `$PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW stop`

Execute testes com o upgrade dry-run com a opção -c

 `$PGBASE_NEW/bin/pg_upgrade -c --old-bindir=$PGBASE/bin --new-bindir=$PGBASE_NEW/bin --old-datadir=$PGDATA --new-datadir=$PGDATA_NEW`

Esta linha abaixo executa o upgrade utilizando 24 threads e linkando inves de copiar os dados (para valer remova a opção -c)

 `pg_upgrade --jobs 24 --link --check --old-bindir=$PGBASE/bin --new-bindir=$PGBASE_NEW/bin --old-datadir=$PGDATA --new-datadir=$PGDATA_NEW`
 
'''ATENÇÃO:'''

Execute o upgrade (sem dry-run e com '--link' e '--jobs'), ou seja, pra valer.

 `$PGBASE_NEW/bin/pg_upgrade --link -v --old-bindir=$PGBASE/bin --new-bindir=$PGBASE_NEW/bin --old-datadir=$PGDATA --new-datadir=$PGDATA_NEW`

Execute o upgrade (sem dry-run, SEM '--link' e COM o '--jobs'), ou seja, pra valer, porém sem linkar as bases antiga-nova (data montado via NFS)

 `$PGBASE_NEW/bin/pg_upgrade --jobs -v --old-bindir=$PGBASE/bin --new-bindir=$PGBASE_NEW/bin --old-datadir=$PGDATA --new-datadir=$PGDATA_NEW`

### Faça os ajustes nas configurações do master
```
 cd $PGDATA_NEW
 cp pg_hba.conf pg_hba.conf-original
 
 git clone https://github.com/carlosadean/pgdbaconf.git OU curl -O https://github.com/carlosadean/pgdbaconf/archive/master.zip
 cp postgresql.conf postgresql.conf-original
 patch postgresql.conf < pgdbaconf/postgresql-13.4.conf-WebApp.patch   # add the correct IP in the listen_addresses parameter
 rm -rf pgdbaconf
 ```
Abra os arquivos postgresql.conf e pg_hba.conf lado a lado e faça as comparações (ver método de automatizar isso)

'''OBS:'''
''na replicação é preciso wal_level=replica, do contrário a replicação não funcionará. https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-SETTINGS''

### Ajustar o script de inicialização no sistema 

Verifique se o script de inicialização precisa de ajustes para que o banco inicialize com o sistema

### Inicializando a nova versão (recomendado somente após upgrade o slave)

 $PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW start

Efetue login e verifique se as tabelas estão lá e se a versão está correta mesmo.

Verifique também se os módulos pg_q3c e pg_healpix estão funcionando,
```
 $PGBASE_NEW/bin/psql -c "\dt"
 $PGBASE_NEW/bin/psql -c "select version();"
```
### Execute os scripts de manutenção gerados pelo pg_upgrade no master (somente após upgrade o slave?) 

 `./analyze_new_cluster.sh`
 
Pare a nova instalação do cluster atual.

  `$PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW stop -m smart`

### Realizando o upgrade no slave 

Após realizar o upgrade no master é preciso fazê-lo também no slave, que deve estar parado durante todo o tempo.

Para isso vá até o passo "criar variáveis de ambiente para nova instalação" e prossiga até o passo "download e instalação dos módulos externos", MAS NÃO EFETUE O INITDB NO SLAVE APENAS INSTALE OS NOVOS BINÁRIOS, em seguida prossiga a partir do master para re-sincronizar os dados. 

O diretório data DEVE estar vazio!

Considerando que as variáveis ainda apontam para o cluster antigo $PGBASE e para o novo $PGBASE_NEW, a partir do master:

 `rsync -v --archive --delete --hard-links --size-only --no-inc-recursive $PGBASE $PGBASE_NEW slave:/data/PostgreSQL`
 
'''OBS:''' 
''não usar / após os nomes e garantir que no slave o diretório seja o nível acima do antigo e do novo cluster.''

### Faça os ajustes nas configurações do slave 

Faça as configurações necessárias para garantir a replicação entre o master->slave

Abra os arquivos postgresql.conf e pg_hba.conf de cada instalação, antiga e nova, lado a lado e faça as comparações (ver método de automatizar isso), lembrando que este é o slave

Basicamente no slave é mudar o parametros listen_addresses e recriar o arquivo recovery.conf

### Inicialize o slave 

Inicialize o slave ANTES DO MASTER e tenha certeza de que tudo funciona e que não há permissão de escrita nele.

 `$PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW start`
 
----
## Issues e anotações diversas 

----

Upgrade 9.2.1 > 13.4

Problema 1

Erro: Ao simular o upgrade 9.2 > 13.4 ocorreram erros relacionados às extentões instaladas.
Solução: remover todas as extensões não utilizadas da antiga versão, instalar na nova versão todas as extensões que ficarem.

Problema 2
Erro: could not load library "$libdir/pg_sphere": ERROR:  could not access file "$libdir/pg_sphere": No such file or directory
Solução: além de remover a extensão com DROP EXTENSION pg_sphere, foi necessário apagar todas as functions existentes. O que pode ser feito a partir do arquivo pg_sphere.sql (use shell script para adequar o arquivo).

----

No slave  na versão 11 após o rsync inicializei o banco e ele ficou num modo de espera, como se pode ver abaixo:
```
 $PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW start
 waiting for server to start....2018-12-04 15:40:18.533 -02 [1635] LOG:  listening on IPv6 address "::1", port 5432
 2018-12-04 15:40:18.533 -02 [1635] LOG:  listening on IPv4 address "127.0.0.1", port 5432
 2018-12-04 15:40:18.534 -02 [1635] LOG:  listening on IPv4 address "10.0.10.41", port 5432
 2018-12-04 15:40:18.534 -02 [1635] LOG:  listening on Unix socket "/tmp/.s.PGSQL.5432"
 2018-12-04 15:40:18.554 -02 [1635] LOG:  redirecting log output to logging collector process
 2018-12-04 15:40:18.554 -02 [1635] HINT:  Future log output will appear in directory "log".
 ........................................................... stopped waiting
 pg_ctl: server did not start in time
```
----

Ao que parece ele fica eternamente aguardando por algo, o master estava parado.
```
 [postgres@slave data]$ ps ux
 USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
 postgres  1283  0.0  0.0 159356  2332 ?        S    Dec03   0:10 sshd: postgres@pts/0
 postgres  1284  0.0  0.0 116468  3256 pts/0    Ss   Dec03   0:02 -bash
 postgres  1635  0.0  0.8 687328 32752 pts/0    S    15:40   0:00 /data/PostgreSQL/11/bin/postgres -D /data/PostgreSQL/11/data
 postgres  1636  0.0  0.0 127008   908 ?        Ss   15:40   0:00 postgres: logger   
 postgres  1637  0.0  0.0 687460  1204 ?        Ss   15:40   0:00 postgres: startup   waiting for 000000010000000000000001
 postgres  1655  0.0  0.0 155324  1848 pts/0    R+   15:41   0:00 ps ux
```
----

Tentei parar e restartar, a partir daí não inicializou mais e o log apresentava o erro abaixo.

COMANDOS:
```
 $PGBASE_NEW/bin/pg_ctl -D $PGDATA_NEW start
 waiting for server to start....2018-12-04 15:46:13.156 -02 [1705] LOG:  listening on IPv6 address "::1", port 5432
 2018-12-04 15:46:13.156 -02 [1705] LOG:  listening on IPv4 address "127.0.0.1", port 5432
 2018-12-04 15:46:13.156 -02 [1705] LOG:  listening on IPv4 address "10.0.10.41", port 5432
 2018-12-04 15:46:13.157 -02 [1705] LOG:  listening on Unix socket "/tmp/.s.PGSQL.5432"
 2018-12-04 15:46:13.177 -02 [1705] LOG:  redirecting log output to logging collector process
 2018-12-04 15:46:13.177 -02 [1705] HINT:  Future log output will appear in directory "log".
 stopped waiting
 pg_ctl: could not start server
```

LOG:
```
 2018-12-04 15:47:12.131 -02 [1718] LOG:  database system was interrupted while in recovery at log time 2018-12-04 15:45:57 -02
 2018-12-04 15:47:12.131 -02 [1718] HINT:  If this has occurred more than once some data might be corrupted and you might need to choose an earlier recovery target.
 2018-12-04 15:47:12.211 -02 [1718] LOG:  entering standby mode
 2018-12-04 15:47:12.212 -02 [1718] WARNING:  WAL was generated with wal_level=minimal, data may be missing
 2018-12-04 15:47:12.212 -02 [1718] HINT:  This happens if you temporarily set wal_level=minimal without taking a new base backup.
 2018-12-04 15:47:12.212 -02 [1718] FATAL:  hot standby is not possible because wal_level was not set to "replica" or higher on the master server
 2018-12-04 15:47:12.212 -02 [1718] HINT:  Either set wal_level to "replica" on the master, or turn off hot_standby here.
 2018-12-04 15:47:12.212 -02 [1716] LOG:  startup process (PID 1718) exited with exit code 1
 2018-12-04 15:47:12.212 -02 [1716] LOG:  aborting startup due to startup process failure
 2018-12-04 15:47:12.215 -02 [1716] LOG:  database system is shut down
```
----

Volume ocupado pela replicação é quase o mesmo da instalação antiga.
```
 [postgres@master PostgreSQL]$ du -khs 11
 323M	11

 [postgres@master PostgreSQL]$ du -khs 9.2
 383M	9.2
```
***
Se usar o parâmetro --link ocupa muito menos (nem tanto). Em outro teste com mais dados o '''''11''''' ocupou 43% do antigo, o que eleva para acima o volume de ocupação de disco já que não será possível excluir o antigo que está linkado ao novo.
```
 [postgres@master PostgreSQL]$ du -khs 11/data
 41M	11/data

 [postgres@master PostgreSQL]$ du -khs 9.2/data
 245M	9.2/data
```
----

Como tive que adotar o uso do parâmetro --link no pg_upgrade, haja vista que não tenho espaço suficiente na máquina para o upgrade já que a cópia do 'data' atualizado junto com o antigo 'data' chegaria a 30TB, o uso desse parâmetro é útil, mas **vai me gerar um outro problema se a proporção de uso de disco for a mesma identificada nos testes.**

Hoje tenho 15TB de 23TB ocupados no /data, nos testes que fiz o resultado foi que o novo 'data' ocupa 43% do tamanho do antigo. Traduzindo isso pra minha realidade seriam 6TB do novo + 15TB do antigo, que não poderá ser apagado devido o uso do --link, então minha base ficaria com um total de 21TB, se essa proporção se mantiver isso deixará o servidor quase sem espaço no /data.

A solução que vejo é montar um diretório via NFS, ou outro protocolo, db6:/data/PostgreSQL/11/data -> db4:/data/PostgreSQL/11/data, fazer o upgrade nela, remover o data da 9.2. Por fim, desmontar o data da 11 e remontar em db4:/data/PostgreSQL/11/data_new, executar o rsync de db4:/data/PostgreSQL/11/data_new -> db4:/data/PostgreSQL/11/data, inicializar o novo cluster.

----

Links com dicas para troubleshotting

https://xtupleuniversity.xtuple.com/library/articles/how-set-log-shipping-replication