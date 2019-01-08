val filePath = "/home/lakki/suntrust.csv"
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)+","+rec.getInt(7)))
    val brodMap =mapRDD.collectAsMap()
    val brodMaps = sc.broadcast(brodMap)
   val  filterDF = sTrustDF.select(col("name"),col("parent_node"),col("leaf"),col("level")).filter(col("leaf")==="true")

    val finalMap=filterDF.rdd.map(rec=> {
      var level = rec.getInt(3)
      //level=level-1
      var parent_nodes=rec.getString(1)
      var keyNode = parent_nodes
      while(level>=2){
        var parent_node = brodMaps.value.get(keyNode).get
        keyNode=parent_node.split(",")(0)
        level=parent_node.split(",")(1).toInt
        parent_nodes=parent_nodes+"|"+keyNode
        level=level-1
      }
      (rec.getString(0),parent_nodes)
    })
    finalMap.collect.foreach(println)