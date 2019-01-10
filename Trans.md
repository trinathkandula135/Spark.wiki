/**
      * Here while reading from table, 
      * remove the first 2 line filePath line & 'val sTrustDF =....' line also 
      * then add all the code to required to connect to db from hiveCOntext then 
      * add the below line
      * val sTrustDF = hiveContext.sql(....)
      * 
      * 
      */
    val filePath = "/home/lakki/suntrust.csv"
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    val mapRDD=sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)))
    //cost Center data, reading in name,parent_node, name:description, parent_node:description
    val costCenRDD = sTrustDF.rdd.map(rec=>(rec.getString(1),rec.getString(4)+"::"+rec.getString(2)+"::"+rec.getString(5)))
    val brodMaps = sc.broadcast(mapRDD.collectAsMap())
    val finalMap=mapRDD.map(rec=> {
      var parent_nodes=rec._2
      var keyNode = parent_nodes
      while(!keyNode.equals("NONE")){
       // var parent_node = brodMaps.value.getOrElse(keyNode, "NONE")
        keyNode=brodMaps.value.getOrElse(keyNode, "NONE")//parent_node
        if(!keyNode.equals("NONE"))
        parent_nodes=parent_nodes+"|"+keyNode
      }
      (rec._1,parent_nodes)
    })
    
    // destoring the broadcast variable which is of no use.
    brodMaps.destroy()
    
    // Broadcast the cost center Map in distributed cache.
    val costCenMap = sc.broadcast(costCenRDD.collectAsMap())

    /**
      * The following code is required if the Node,Parent_Node chain data need to store
      * else where in CSV format through Data frame.
      * 
      */

    /*val schema = new StructType()
      .add(StructField("node", StringType, true))
      .add(StructField("parentList", StringType, true))
    val finalDF=sqlContext.createDataFrame(finalMap.map(rec=>Row(rec._1,rec._2)),schema)

    finalDF.write.format("com.databricks.spark.csv").save("path")*/
    
    //Check the output of map transformation.
    finalMap.collect.foreach(println)

    /**
      * creation of CostCenter Map2
      * read the node name, then get the node description and parent_node descriptin.
      * traverse through all the elements in the MapRDD which has (node,parent_node) info
      * and construct the final cost center map. 
      */
    
    val costCtrMap=mapRDD.map(rec=> {
      var parent_node=costCenMap.value.getOrElse(rec._1, "NONE")
      var keyNode = parent_node.split("::")(0)
      var node_desc = parent_node.split("::")(1)
      parent_node=parent_node.split("::")(2)
      while(!keyNode.equals("NONE")){
        keyNode=costCenMap.value.getOrElse(keyNode, "NONE")//parent_node

        if(!keyNode.equals("NONE")){
          node_desc =node_desc+"|"+keyNode.split("::")(1)
          parent_node=keyNode.split("::")(2)
          keyNode = keyNode.split("::")(0)
        }
        else {
          node_desc=node_desc+"|"+parent_node
        }
      }
      (rec._1,node_desc)
    })

    /**
      * Save the Cost Center Map2 else where in CSV format through df.
      * 
      */
    val costSchema = new StructType()
      .add(StructField("node", StringType, true))
      .add(StructField("parentList", StringType, true))
    val finalCostCenterDF=sqlContext.createDataFrame(finalMap.map(rec=>Row(rec._1,rec._2)),costSchema)

    finalCostCenterDF.write.format("com.databricks.spark.csv").save("path")
    costCtrMap.collect.foreach(println)