1. VMの新規作成  
`docker-machine create dev`

2. ソースコードを置いているディレクトリをNFSでマウントする  
`docker-machine-nfs dev --shared-folder=[ディレクトリのパス]`

3. nginx-proxyを起動する  
`docker run --name proxy -d -p 80:80 -p 443:443 -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy`

4. 各プロジェクト用のコンテナを起動する  
`docker run --name [プロジェクト名] -v [VM側のディレクトリのパス]:[コンテナ側のディレクトリのパス] --privileged -dit -e VIRTUAL_HOST=[内部接続用のドメイン] [使用するDocker Image]`

