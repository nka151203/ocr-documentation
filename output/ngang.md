<div style="text-align: center;">Figure 4: Variations of FPN architectures in YOLOv8[23</div>


The performance of the YOLOv8 models is a direct result of the architectural improvements and optimizations over previous versions. The following table presents a comprehensive overview of the YOLOv8 model variants, including the number of parameters, accuracy in terms of mean Average Precision (mAP@0.5), and inference times on both CPU and GPU platforms for a standard 640-pixel image size.




<div style="text-align: center;"><html><body><table border="1"><tr><td>Model</td><td>Params (Million)</td><td>Accuracy (mAP@0.5)</td><td>CPU Time (ms)</td><td>GPU Time (ms)</td></tr><tr><td>YOLOv8n</td><td>2.0</td><td>47.2</td><td>42</td><td>5.8</td></tr><tr><td>YOLOv8s</td><td>9.0</td><td>58.5</td><td>06</td><td>6.0</td></tr><tr><td>YOLOv8m</td><td>25.0</td><td>66.3</td><td>210</td><td>7.8</td></tr><tr><td>YOLOv8l</td><td>55.0</td><td>69.8</td><td>400</td><td>9.8</td></tr><tr><td>YOLOv8x</td><td>90.0</td><td>71.5</td><td>720</td><td>11.5</td></tr></table></body></html></div>


<div style="text-align: center;">Table 2: Performance metrics for the YOLOv8 models.</div>


The table illustrates the trade-offs inherent in each model of the YOLOv8 series. The smallest model, YOLOv8n, while offering the fastest inference times, provides lower accuracy compared to its larger counterparts. This makes YOLOv8n particularly well-suited for edge computing applications where speed is paramount, and computational resources are limited . On the other end of the spectrum, YOLOv8x delivers the highest accuracy, making it ideal for use cases where precision is critical, such as in medical imaging or security applications, but requires more powerful hardware to run efficiently.



These results emphasize the flexibility of the YOLOv8 architecture, allowing developers to choose a model that best fits the specific requirements of their application, whether that be speed, accuracy, or a balance of both.