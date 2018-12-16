 def getHbaseConfig()={

    val TTABLE = progprops.getProperty("pcrTable");
    val htable = new HTableDescriptor(TTABLE)
    htable.addFamily(new HColumnDescriptor(progprops.getProperty("columnFamily_j")))
    htable.addFamily(new HColumnDescriptor(progprops.getProperty("columnFamily_d")))
    htable.addFamily(new HColumnDescriptor(progprops.getProperty("columnFamily_r")))
    val conf = HBaseConfiguration.create()
    // set JobConfiguration variables for writing to HBase
    val jobConfig: JobConf = new JobConf(conf, this.getClass)
    jobConfig.set(TableOutputFormat.OUTPUT_TABLE, TTABLE)
    jobConfig.setOutputFormat(classOf[TableOutputFormat])
    val admin = new HBaseAdmin(conf)
    if (!admin.isTableAvailable(TTABLE)) {
      println("Table Not Available")
      admin.createTable(htable)
    }
    
    jobConfig
  }

  def saveToHBase(df: DataFrame, tableName: String, hbaseJobConf: JobConf) = {
    if(hbaseJobConf == null ){
      df.map(row => this.convert(row)).count
    }else{
      df.map(row => this.convert(row)).saveAsHadoopDataset(hbaseJobConf)
    }
    
  }
  
  def convert(row: Row): (ImmutableBytesWritable, Put) = {
    val current_user=System.getProperty("user.name")
    val rowkey = row.getAs[String]("rxClaimId")+"-"+row.getAs[String]("rxClaimSequenceNumber")+"-"+row.getAs[String]("statusCode")+"-"+row.getAs[String]("claimProcessorCode")
    val p = new Put(Bytes.toBytes(rowkey))
    p.add(cfDataBytes, Bytes.toBytes("CRT_REC_USR_NME"), Bytes.toBytes(s"$current_user"))
    
    val hbaseColumns = DataFrameUtils.hBaseColumns;
    hbaseColumns.foreach{ case((colFamily,hBaseCol),rowCol) =>
      val rowValue = s"${row.getAs(rowCol)}"
      if( !rowValue.equalsIgnoreCase("null") || hBaseCol == "enterprisePersonId" || hBaseCol == "enterpriseMemberId"){
        if( colFamily.equalsIgnoreCase("d") )
          p.add(cfDataBytes, Bytes.toBytes(hBaseCol), Bytes.toBytes(rowValue))
        else if(colFamily.equalsIgnoreCase("r"))
          p.add(cfRBytes, Bytes.toBytes(hBaseCol), Bytes.toBytes(rowValue))
        else
          p.add(cfJsonBytes, Bytes.toBytes(hBaseCol), Bytes.toBytes(rowValue)) 
      }
    }
     
    (new ImmutableBytesWritable, p)
  }
} //object end


