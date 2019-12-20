## Performance

From a JSON of 10.45M:
- Deserialization: ~0.895s => 11.68Mo/s
- Read: ~0.001s
- Serialization: ~0.304s => 34.37Mo/s

From a JSON of 339.06M:
- Deserialization: ~3.301s => 102.71Mo/s
- Read: ~0.001s
- Serialization: ~1.173s => 289.05Mo/s

From a JSON of 1.27G:
- Deserialization: ~12.942s => 98.22Mo/s
- Read: ~0s
- Serialization: ~6.089s => 208.77Mo/s

![Graph - Complexity x Rate](http://docs.faihy.org/fractale/images/graph_complexity_x_rate.png)
![Graph - Size x Rate](http://docs.faihy.org/fractale/images/graph_size_x_rate.png)
