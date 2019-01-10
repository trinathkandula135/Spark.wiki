Hello Trinath,
PFA,
The complete code that you can store the output in CSV format.
val filePath = "/home/lakki/suntrust.csv"
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)))
    val brodMap =mapRDD.collectAsMap()
    val brodMaps = sc.broadcast(brodMap)
   val  filterDF = sTrustDF.select(col("name"),col("parent_node"))

    val finalMap=filterDF.rdd.map(rec=> {
      var parent_nodes=rec.getString(1)
      var keyNode = parent_nodes
      while(!keyNode.equals("NONE")){
        var parent_node = brodMaps.value.getOrElse(keyNode, "NONE")
        keyNode=parent_node
        if(!keyNode.equals("NONE"))
        parent_nodes=parent_nodes+"|"+keyNode
      }
      (rec.getString(0),parent_nodes)
    })
   
  /* This logic to insert the output in csv file format via data frame. Converting RDD into Dataframe with schema.

  import org.apache.spark.sql.types.{StringType, StructField, StructType}
  import org.apache.spark.sql.Row
    
  val schema = new StructType().add(StructField("node", StringType, true)).add(StructField("parentList", StringType, true))
    val finalDF=sqlContext.createDataFrame(finalMap.map(rec=>Row(rec._1,rec._2)),schema)

    finalDF.write.format("com.databricks.spark.csv").save("path")  //Repath the path with actual path