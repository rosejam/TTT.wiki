![image](uploads/fdf8ad3c85d23deaad1491f81f68b9d6/image.png)



### 과학적표기(+1e5) 삭제

```
plt.gca().get_yaxis().get_offset_text().set_visible(False)
```

![image](uploads/2007636e0a14e476331c84a67bc1418f/image.png)



### 과학적표기법 사용 X

```
import matplotlib.ticker
...
plt.gca().get_yaxis().set_major_formatter(matplotlib.ticker.ScalarFormatter())
plt.gca().get_yaxis().get_major_formatter().set_scientific(False)
plt.gca().get_yaxis().get_major_formatter().set_useOffset(False)
```

![image](uploads/7ebabc54984ed3322308fc6a2298a67c/image.png)