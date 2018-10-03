

## Server
To run the imageflow server
```bash
cargo run --bin imageflow_server start --port 39876 --data-dir=./imageflow_data --mount /meumobi/:ir4_http:https:://meumobi.com/uploads/ --mount /firebase/:ir4_http:https:://infomobi.page.link/
```

## Cache
Cache dir 
```bash
/root/imageflow/imageflow_server/imageflow_data
```
I couldn't find how to manage cache, but checking imageflow_data it only uses 250mb 

## Basic commands
Official [docs](https://imageresizing.net/docs/basics).  

## Imageflow source
[https://github.com/imazen/imageflow](https://github.com/imazen/imageflow)

