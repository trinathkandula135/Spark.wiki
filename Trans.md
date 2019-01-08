 val filePath = "/home/lakki/suntrust.csv"
    val sTrustDF = sqlConext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(4)+","+rec.getInt(7),rec.getString(1)))
    val brodMap =mapRDD.collectAsMap()
    val brodMaps = sc.broadcast(brodMap)
//    print(brodMaps.value.get("HLOB:CONS_SEG").get)
   val  filterDF = sTrustDF.select(col("name"),col("parent_node"),col("leaf"),col("level")).filter(col("leaf")==="true")

    val finalMap=filterDF.rdd.map(rec=> {
      var level = rec.getInt(3)
      level=level-1
      var parent_nodes=rec.getString(1)
      if(level>=2){
        val parent_node = brodMaps.value.get(parent_nodes+","+level).get
        //println(parent_node)
        parent_nodes="|"+parent_node
        level=level-1
      }
      (rec.getString(0),parent_nodes)
    })
    finalMap.collect