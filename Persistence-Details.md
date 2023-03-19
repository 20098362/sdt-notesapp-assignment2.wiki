# **Persistence Types and Details**

## Types of persistence present
* XML
* JSON
* YAML

The YAML persistence format uses the StaxDriver() from xstreme to convert the notes currently in the notes ArrayList into a .yaml file type (notes.yaml).
Using Gradle, the YAML dependence (implementation("com.charleskorn.kaml:kaml:0.52.0")) is imported from [this Github page.](https://github.com/charleskorn/kaml)

To *swap between persistence formats*, at the top of the Main.kt file are commented out XML and JSON utilization values. Commenting out the current persistence format in exchange for another format allows for seamless switching between formats.

### Main.kt Persistence Values
![per](https://user-images.githubusercontent.com/97962691/226148757-bc88fdd3-4bfc-4f6e-80ba-95cae503a5c1.PNG)
