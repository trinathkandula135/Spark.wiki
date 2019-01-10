    val filePath = "/home/lakki/suntrust.csv"
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)))
    val costCenRDD = sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)+"::"+rec.getString(2)))
    // Broadcast the cost center Map in distributed cache.
    val costCenMap = sc.broadcast(costCenRDD.collectAsMap())
    val finalMap=mapRDD.map(rec=> {
      var parent_nodes=rec._2
      var keyNode = parent_nodes
      while(!keyNode.equals("NONE")){
        keyNode=costCenMap.value.getOrElse(keyNode, "NONE")//parent_node
        keyNode = keyNode.split("::")(0)
        if(!keyNode.equals("NONE"))
          parent_nodes=parent_nodes+"|"+keyNode
      }
      (rec._1,parent_nodes)
    })
    
    /**
      * The following code is required if the Node,Parent_Node chain data need to store
      * else where in CSV format through Data frame.
      *
      */

    val schema = new StructType().add(StructField("node", StringType, true)).add(StructField("parentList", StringType, true))
    val finalDF=sqlContext.createDataFrame(finalMap.map(rec=>Row(rec._1,rec._2)),schema)
    
   // finalDF.write.format("com.databricks.spark.csv").save("path")

    //Check the output of finalDF dataframe.
    finalDF.show(false)

    /**
      * creation of CostCenter Map2
      * read the node name and node description.
      * traverse through all the elements in the MapRDD which has (node,parent_node) info
      * and construct the final cost center map.
      */

    val costCtrMap=mapRDD.map(rec=> {
      var parent_node=costCenMap.value.getOrElse(rec._1, "NONE")
      var keyNode = parent_node.split("::")(0)
      var node_desc = parent_node.split("::")(1)
      while(!keyNode.equals("NONE")){
        keyNode=costCenMap.value.getOrElse(keyNode, "NONE")//parent_node
        if(!keyNode.equals("NONE")){
          node_desc =node_desc+"|"+keyNode.split("::")(1)
          keyNode = keyNode.split("::")(0)
        }
      }
      (rec._1,node_desc)
    })

    /**
      * Save the Cost Center Map2 else where in CSV format through df.
      *
      */
    val costSchema = new StructType().add(StructField("node", StringType, true)).add(StructField("nodeDescList", StringType, true))
    val finalCostCenterDF=sqlContext.createDataFrame(costCtrMap.map(rec=>Row(rec._1,rec._2)),costSchema)

    val mergedDF =finalCostCenterDF.join(finalDF, finalCostCenterDF("node")===finalDF("node")).select(finalCostCenterDF("node"),finalCostCenterDF("nodeDescList"),finalDF("parentList"))
    mergedDF.write.format("com.databricks.spark.csv").save("path")
    
    // to view the merged output
    mergedDF.show(false)