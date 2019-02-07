

## Server
To run the imageflow server
on `imageflow/imageflow_server`
```bash
$ cargo run --bin imageflow_server --release start --port 39876 --data-dir=./imageflow_data --mount /meumobi/:ir4_http:https:://meumobi.com/uploads/ --mount /firebase/:ir4_http:https:://infomobi.page.link/  --mount /int-firebase/:ir4_http:https:://intinfomobi.page.link/ &
```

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

