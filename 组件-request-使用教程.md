### request

#### url_format

- args:

`url`: 要请求的 `url`

`global_type`: 全局变量保存的变量 `_storage`, `_system`, `_db_args`, 具体的参数都是从这里面获取来 `format` 的


#### browser

浏览器请求，有 `cookie` 会自动读取，这个对于需要登录的访问非常方便

- args:

`url`: 要请求的 `url`

`global_type`: 全局变量保存的变量 `_storage`, `_system`, `_db_args`, 具体的参数都是从这里面获取来 `format` 的


#### default

- args:

`url`: 要请求的 `url`

`global_type`: 全局变量保存的变量 `_storage`, `_system`, `_db_args`, 具体的参数都是从这里面获取来 `format` 的

`data`: 要请求携带的参数数组

`method`: 请求的方法

