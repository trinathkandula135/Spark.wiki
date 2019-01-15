val filePath = "/home/lakki/suntrust.csv"
    val filePath1 = "/home/lakki/sample_data.csv"
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)))
    val costCenRDD = sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)+"::"+rec.getString(2)+"::"+rec.getString(5)))
    val sourceDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath1)
    //val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(2),rec.getString(4)))
    val parentDF = sourceDF.select(col("name"),col("description"),col("parent_node"))
    // Broadcast the cost center Map in distributed cache.
    val costCenMap = sc.broadcast(costCenRDD.collectAsMap())

    val costCtrMap=mapRDD.map(rec=> {
      var parent_node=costCenMap.value.getOrElse(rec._1, "NONE")
      var keyNode = parent_node.split("::")(0)
      var node_desc = parent_node.split("::")(1)
      var parent_desc = parent_node.split("::")(2)
      var parent_nodes=rec._2
      while(!keyNode.equals("NONE")){
        keyNode=costCenMap.value.getOrElse(keyNode, "NONE")//parent_node
        if(!keyNode.equals("NONE")){
          node_desc =node_desc+"|"+keyNode.split("::")(1)
          parent_desc = parent_desc+"|"+keyNode.split("::")(2)
          keyNode = keyNode.split("::")(0)
          parent_nodes=parent_nodes+"|"+keyNode
        }
      }
      (rec._1, parent_nodes,node_desc,parent_desc)
    })

    val costSchema = new StructType().add(StructField("node", StringType, true)).add(StructField("parentNodeList", StringType, true)).add(StructField("nodeDescList", StringType, true)).add(StructField("parentDescList", StringType, true))
    val finalCostCenterDF=sqlContext.createDataFrame(costCtrMap.map(rec=>Row(rec._1,rec._2,rec._3,rec._4)),costSchema)
    val mergeDF =parentDF.join(finalCostCenterDF,parentDF("parent_node")===finalCostCenterDF("node"),"leftouter").select(parentDF("name"),parentDF("description"),finalCostCenterDF("parentNodeList"),finalCostCenterDF("nodeDescList"),finalCostCenterDF("parentDescList"))

    mergeDF.show(false)