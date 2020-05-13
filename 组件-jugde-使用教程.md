### judge

#### enable_click_loop

可点击元素循环，不然中断循环

- args:

`xpath`: 点击元素 `xpath`

#### display_click_loop

元素隐藏未出现，出现中断循环

- args:

`xpath`: 元素 `xpath`
 

#### has_class_terminate

元素有某个 `class` 就中断循环， 比如有些下一页按钮会添加 `class` 进行不可点击

- args:

`xpath`: 元素 `xpath`

`class`: 要匹配的 `class`

#### not_has_element_terminate

没有这个元素就中断循环， 比如有些下一页按钮在最后一页后会消失不见

- args:

`xpath`: 元素 `xpath`
