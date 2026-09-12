# Memory Usage Comparison Table - Flyweight Pattern

| Metric | With Flyweight | Without Flyweight |
| :--- | :--- | :--- |
| **Large objects created** | 2 | 100,000 |
| **Memory consumed (MB)** | ~ 2 MB | ~ 4 MB |

> [!NOTE]
> **Analysis:**
> - **Large objects created:** With the Flyweight pattern, only **2** `Gunter` objects were created (storing the intrinsic state), whereas the non-flyweight version instantiated **100,000** heavy `CompleteGunter` objects that redundantly store the strings "Normal"/"With hat" and "Wenk".
> - **Memory:** At a small scale (100,000 objects), the difference in Java might just be a few megabytes due to the JVM's String reference optimizations and fast Garbage Collector cleanup. However, at a larger scale (e.g., millions of penguins), the non-flyweight version would quickly fill up the heap and throw an `OutOfMemoryError`, whereas the Flyweight implementation keeps the memory footprint nearly constant for the intrinsic state.
