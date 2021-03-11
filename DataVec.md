# Introduction
**DataVec** a vectorization and ETL (**E**xtract **T**ransform and **L**oad) is an important library in deeplearning4j because sometimes or even most of the time the data are not in the right format that neural networks can understand. So you need to ensure that the data are in the right format. </br>
You can use many other tools to do that for example if you are familiar with **Python** you should know **Pandas**. But if you use
 **Deeplearning4j** you can process your data by using **DataVec** Library. And this is what we are going to see in the next section. 

**DataVec** is input/output format system and supports many types of input data like **text, csv, images, audio, video** and you can also write your own custom input format.</br> 
We use iris dataset as an example in its original format. Here is an overview of the content of the file that contains iris data.</br>

>  ![Iris overview](https://github.com/silahi/deeplearning4j-examples/blob/images-resources/images/iris-overview%202021-03-11.png)

> As you can see, we cannot use these data as they are to train a neural network with. So we need to process the data. </br>
> We have to remove the first line that contains the description of the features. in our case : the **Sepal Length, Sepal Width, Petal Length and Petal Width**. We also  need to transform our categorical data **Iris-setosa, Iris-versicolor and Iris-virginica** to numerical data before put them to a 
> **neural network** for a training process. That is why we need **DataVec**. 

***

* # Loading Data
With Datavec, we can load : </br>
* A single file in a directory
* Everything in a specific directory recursively or non-recursively  
* Each file in a diretcory recursively or non-recursively
* With a filter
* From a collection of URIs
* From a numbered files
### 1. **Loading a Single file in a directory**

We have just to create an instance of **org.datavec.api.split.FileSplit** and and pass it an other instance of **java.io.File** with the path of the file like this </br>
> ~~~
> String path = "C:/deeplearning4j-tutorials/data/iris.data";
> FileSplit  fileSplit = new FileSplit(new File(path));
> ~~~ 

### 2. **Loading Everything in a specified directory recursively or non-recursively**
We can also load all loadable files in a directory recursively (with the files in the sub-directories) : </br>
> ~~~ 
> String dir = "C:/deeplearning4j-tutorials/data/";
> FileSplit  fileSplit = new FileSplit(new File(dir), null, true); // the true flag specify whether load files recursively or not
> ~~~ 
**By default the files are loaded resursiveley**
> ~~~ 
> String dir = "C:/deeplearning4j-tutorials/data/";
> FileSplit  fileSplit = new FileSplit(new File(dir));  
> ~~~ 

### 3. **Loading with filters**
Sometimes, we will need to load just files with specific extension in a directory. For example we can have to load images with **jpg** extension. SO we can do it like this : 
> ~~~ 
> String[] extensionsToFilter = new String[]{".jpg"};
> FileSplit fileSplit = new FileSplit(directoryToLook, extensionsToFilter, false); // you should know the role of the false flag
> ~~~ 
> Notice that the extensions are an array of String so you can specify many extensions  

### 4. **Loading data from a colection of URIs**

Here we Create a **FileSplit** that receives a list of URIs. From those URIs we'll create the **CollectionInputSplit** .
We Specify the allowed extensions using an array of String where each entry denotes an extension to be included.
Added extensions with an intuitive approach. eg: "jpg", "png" etc. </br>
> ~~~
> String dir = "C:/deeplearning4j-tutorials/data/"; ll, true); 
> File directoryToLook = new File(dir, "files/cats");  
> FileSplit fileSplit = new FileSplit(directoryToLook, new String[]{".jpg"}, false); 
> CollectionInputSplit collectionInputSplit = new CollectionInputSplit(fileSplit.locations()); 
> Iterator<URI> collectionInputSplitIterator = collectionInputSplit.locationsIterator();
> while (collectionInputSplitIterator.hasNext()) { code }
> ~~~

### 5. **Loading data from numbered files**
**org.datavec.api.split.NumberedFileInputSplit** is useful when you have a sequence of numbered files. For example if you have this form:
> image1.jpg </br>
> image2.jpg </br>
> image3.jpg </br>
.... </br>
>image100.jpg</br>

So we can proceed like this : </br>
> ~~~
> NumberedFileInputSplit split1 = new NumberedFileInputSplit("image%d.jpg",1,5);
> NumberedFileInputSplit split2 = new NumberedFileInputSplit("/path/to/files/prefix-%03d.suffix",1,5); // if numbered labeled starting with zero.
> URI[] split1Uris = split1.locations();
> ~~~

* # Cleaning, Transforming, Saving and Analyzing Data
### 1. Cleaning And Transforming Data
Before all, we need to be familiar with some notions like **Record, RecordReader, RecordWriter, Writable and Schema** : </br>

* **Record** : In **DataVec** a record represents a single entry in a dataset. But most of the time you do not manipulate records directly.
* **RecordReader** : Allow iterating records in a dataset from storage to load data in DataVec and they return writable.
* **Writable** : In DataVec a writable describes each column in a record and they are used to convert each record to a **Tensor/ND-Array format**.
* **Schema** : In reality Data are always dirty. So it is quite rare to find files that have zero errors. So **Schemas** allow us maintain the meaning of the data before using them in something like training a neural Network. </br>
We are going to see here an example of a schema of our iris dataset. But before scheming we pass our **FileSplit** into a record reader.

> ~~~
> String path = "C:/deeplearning4j-tutorials/data/iris.data";
> FileSplit fileSplit = new FileSplit(new File(path));
> // We skip the fist line of our dataset and we precise the  delimiter character a comma in our case       
> RecordReader rr = new CSVRecordReader(1, ',');
> rr.initialize(fileSplit); // the we initialize the record reader
> ~~~
So we can create our schema to describe how we will transform our data 

~~~
Schema schema = new Schema.Builder()
         .addColumnsString("Sepal Length", "Sepal Width", "Petal Length", "Petal Width")
         .addColumnCategorical("Species", "Iris-setosa", "Iris-versicolor", "Iris-virginica")
         .build();
~~~
The schema Builder has more different options but we do not describe all here, So for more details refer to the documentation or the official website of **Deeplearning4j** 

Now, as we have our schema, we are going to Transform our data By using **TransformProcess and LocalTransform** to Transform our categorical data to Integer. Notice that if you use **Spark** The process is defferent :
~~~
 List<List<Writable>> originalData = new ArrayList<>();
 while (rr.hasNext()) {
     originalData.add(rr.next());
 } 
 rr.close();
 TransformProcess tProcess = new TransformProcess.Builder(schema)
       .categoricalToInteger("Species")
       .build();
 List<List<Writable>> processedData = LocalTransformExecutor.execute(originalData, tProcess);        
~~~ 
Similarly the Transform Process has more different options that we did not use here so **Documentation for more details**.
### 2.Saving Our Transformed Data
After Data processing, we can now save the data by using a **RecordWriter** like CSVRecordWriter in this example.
~~~
File output = new File("C:/deeplearning4j-tutorials/data/iris-proc.csv");
RecordWriter rw = new CSVRecordWriter();
Partitioner p = new NumberOfRecordsPartitioner(); 
rw.initialize(new FileSplit(output), p);  
rw.writeBatch(processedData); 
rw.close();
~~~ 
### 3. Data Analysis
Sometimes Data are too large or too abstract that it is very difficult to analyze and estimate **Statistics** on certain columns or patterns manually.
DataVec comes with some helper utilities for performing a data analysis, and maximums, means, minimums, and other useful metrics.
~~~
DataAnalysis analysis = AnalyzeLocal.analyze(schema, rr);
HtmlAnalysis.createHtmlAnalysisFile(analysis, new File("C:/deeplearning4j-tutorials/data/iris-html-analysis.html"));
System.out.println(analysis);
~~~