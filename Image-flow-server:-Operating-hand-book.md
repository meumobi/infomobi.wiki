

## Server
To run the imageflow server
on `imageflow/imageflow_server`
```bash
$ sudo cargo run --bin imageflow_server --release start --port 39876 --data-dir=./imageflow_data --mount /meumobi/:ir4_http:https:://meumobi.com/uploads/ --mount /firebase/:ir4_http:https:://infomobi.page.link/  --mount /int-firebase/:ir4_http:https:://intinfomobi.page.link/ > /var/log/imageflow.log &
```

### Upgrade Version
Open dir
```bash
cd imageflow
```
Move current branch to a backup branch 
```bash
git checkout -b [newbranch]
```
get latest code
```bash
git fetch —all
```
checkout to latest release (sometimes there are some fixes only on master)
```bash
git checkout [releasebranch]
```
or
```bash
git checkout master
```
```bash
git pull origin master 
```
### Dependencies
The main dependency is rust so check which version is necessary [here](https://github.com/imazen/imageflow#linux-pre-requisites) 
```bash
rustc -V
```

### Reinstall Rust and Dependencies
If you have a different version you must to uninstall before install the right version  
To uninstall
```bash
rustup self uninstall
```
To install
```bash
`curl https://sh.rustup.rs -sSf | sh -s -- -y --default-toolchain beta`
```
Install ddsim
```bash
cargo install dssim
```

### Build
clean 
```bash
./build.sh clean
```
Must to pass all tests, the main problems are with rust version or channel (stable, beta, and nightly) 
```bash
 ./build.sh test 
 ```
Build a release version of imageflow, it take a long time (40~min)
```bash
./build.sh release
```
Build imageflow_server release
```bash
cargo build --package imageflow_server --release
```

### Running
Open dir
```bash
cd imageflow_server
```
Run server, with --release param and & on eof to run in backgroung
```bash
cargo run --bin imageflow_server --release start --port 39876 --data-dir=./imageflow_data --mount /meumobi/:ir4_http:https:://meumobi.com/uploads/ --mount /firebase/:ir4_http:https:://infomobi.page.link/  --mount /int-firebase/:ir4_http:https:://intinfomobi.page.link/ &
```

### Buckets
```--mount /[bucketName]/:ir4_http:https:://[originDomain]/```
- bucketName: identify the bucket on a url request `[imageflow.server.url]/[bucketName]/[image.path]`
- originDomain: server with original file

  - Original file: [http://meumobi.com/uploads/items/7006920.jpg](http://meumobi.com/uploads/items/7006920.jpg)
  - Bucket: `--mount /meumobi/:ir4_http:https:://meumobi.com/uploads/`
  - Url request to imageflow server: [https://imageflow.meumobi.com/meumobi/items/7006920.jpg?width=100](https://imageflow.meumobi.com/meumobi/items/7006920.jpg?width=100)

## Cache
Cache dir 
```bash
/root/imageflow/imageflow_server/imageflow_data
```
According with this [issue](https://github.com/imazen/imageflow/issues/204)
> At the moment, you would want to use your web server's disk cache for production use. Both IIS and NGINX offer one.


## Basic commands
Official [docs](https://imageresizing.net/docs/basics).  

## Imageflow source
[https://github.com/imazen/imageflow](https://github.com/imazen/imageflow)

