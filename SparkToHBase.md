package com.pharmaclaim.thread

import java.util.Properties
import org.apache.spark.sql.functions.get_json_object
import org.apache.spark.sql.functions.udf
import org.apache.hadoop.hbase.HColumnDescriptor
import org.apache.hadoop.hbase.HTableDescriptor
import org.apache.hadoop.hbase.HBaseConfiguration
import org.apache.hadoop.hbase.client.HBaseAdmin
import org.apache.hadoop.hbase.client.Put
import org.apache.hadoop.hbase.io.ImmutableBytesWritable
import org.apache.hadoop.hbase.mapred.TableOutputFormat
import org.apache.hadoop.hbase.util.Bytes
import org.apache.hadoop.mapred.JobConf
import org.apache.spark.Logging
import org.apache.spark.SparkConf 
import org.apache.spark.SparkContext
import org.apache.spark.sql.DataFrame
import org.apache.spark.sql.Row
import org.apache.spark.sql._
import org.apache.spark.sql.functions.concat_ws
import org.apache.spark.storage.StorageLevel
import org.apache.spark.streaming.Seconds
import org.apache.spark.streaming.StreamingContext
import org.apache.spark.streaming.receiver.Receiver

import javax.jms.Connection
import javax.jms.MessageConsumer
import javax.jms.Queue
import javax.jms.QueueConnection
import javax.jms.QueueConnectionFactory
import javax.jms.QueueSession
import javax.jms.TextMessage
import javax.naming.Context
import javax.naming.InitialContext
import org.apache.hadoop.hbase.HTableDescriptor
import org.apache.spark.sql.functions._
import org.apache.spark.sql.catalyst.expressions.GenericRowWithSchema
import scala.util.Try
import java.util.Date
import java.io.FileInputStream
import java.util.Calendar
import org.json.JSONArray
import org.apache.commons.lang3.math.NumberUtils
import org.json.JSONObject
import com.primetherapeutics.spark.streaming._
import java.util.concurrent.Executor
import java.util.concurrent.Executors
import java.util.concurrent.TimeUnit

object SparkToHBase {

  val progprops: Properties = new Properties
  val Debug = 1;
  val cfDataBytes: Array[Byte] = Array('d'); 
  var hbaseJobConf:JobConf = null

  def main(args: Array[String]) {

    val TTABLE = progprops.getProperty("pcrTable");
    
    hbaseJobConf = getHbaseConfig(); //cluster

    val sparkConf = new SparkConf().setAppName("WSO2Receiver").setMaster(master)
    //sparkConf.set("spark.driver.allowMultipleContexts", "true")
    val sc = new SparkContext(sparkConf)
    sc.setLogLevel("ERROR")
    val sqlContext = new org.apache.spark.sql.SQLContext(sc)
    val ssc = new StreamingContext(sc, Seconds(batchInterval.toInt))     
    val startTime = System.currentTimeMillis()
    
	import sqlContext.implicits._ 
val df =sqlContext.read.json(sc.wholeTextFiles("/user/ptb07962/Data/claim.json").values)
	val resultDf = df.select(
                        concat_ws("-",df("pharmacyClaim.pharmacyClaimIdentifier.component1"),
                        df("pharmacyClaim.pharmacyClaimVersion.rxClaimSequenceNumber"),
                        df("pharmacyClaim.pharmacyClaimVersion.statusCode"),df("pharmacyClaim.claimProcessorCode")).as("rowkey"),
                        df("pharmacyClaim.pharmacyClaimIdentifier.component1").as("ClaimId"),
                        df("pharmacyClaim.pharmacyClaimVersion.rxClaimSequenceNumber").as("rxClaimSequenceNumber"),
                        df("pharmacyClaim.pharmacyClaimVersion.statusCode").as("statusCode"),
                        df("pharmacyClaim.claimProcessorCode").as("claimProcessorCode"),
                        df("pharmacyClaim.fillDate").as("fillDate"))
	
  } // Main end

  def getHbaseConfig()={

    val TTABLE = progprops.getProperty("pcrTable");
    val htable = new HTableDescriptor(TTABLE)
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

  def saveToHBase(df: DataFrame) = synchronized{
    if(hbaseJobConf == null ){
      df.map(row => this.convert(row)).count
    }else{
      df.map(row => this.convert(row)).saveAsHadoopDataset(hbaseJobConf)
    }
    
  }
  
  def convert(row: Row): (ImmutableBytesWritable, Put) = {
    val current_user=System.getProperty("user.name")
    val rowkey = row.getAs[String]("rxClaimId")
    val p = new Put(Bytes.toBytes(rowkey))
    p.add(cfDataBytes, Bytes.toBytes("CRT_REC_USR_NME"), Bytes.toBytes(s"$current_user"))
    p.add(cfDataBytes, Bytes.toBytes("rxClaimId"), Bytes.toBytes(row.rxClaimId))
    p.add(cfDataBytes, Bytes.toBytes("rxClaimId"), Bytes.toBytes(row.rxClaimId))

    (new ImmutableBytesWritable, p)
  }
  
  
  
  
} //object end

}