import org.apache.spark.sql.SQLContext
import org.apache.spark.{SparkConf, SparkContext}
import org.apache.spark.sql.functions.col

import scala.collection.mutable

object HeirarchyClass {
  def main (args: Array[String]): Unit = {

    val conf = new SparkConf().setMaster("local[8]").setAppName("TestApp")
    val sc = new SparkContext(conf)
    val sqlConext = new SQLContext(sc)

    var nodeNames = scala.collection.mutable.Map[String,String]()
    val filePath = "/home/lakki/suntrust.csv"
    //var nodeNames = mutable.Map[String,String]()
    nodeNames = getNodeNamesInMap(sc, filePath)
    val broadElement  = sc.broadcast(nodeNames)
    val stDF = sqlConext.read.format("com.databricks.spark.csv").option("header","true").option("inferSchema","true").load(filePath)
    import sqlConext.implicits._
    val node_parent_DF=stDF.select($"name",col("parent_node"),col("level"),col("leaf"))
    
    val filterRDD = node_parent_DF.filter($"leaf"==="true")
    
  }


  def getNodeNamesInMap(sc:SparkContext, filePath:String):scala.collection.mutable.Map[String,String]= {
    val teamMap = scala.collection.mutable.HashMap[String, String]()
    val sqlContext = new SQLContext(sc)
    val sTrustDF = sqlContext.read.format("com.databricks.spark.csv").option("header", "true").option("inferSchema", "true").load(filePath)
    import sqlContext.implicits._
    val requiDF = sTrustDF.select($"name", col("parent_node"), col("level"))
    val nodeRDD=requiDF.rdd
    nodeRDD.map(rec=>{
      val fields = rec.mkString.split(",")
      teamMap.put(fields(0), fields(1)+"_"+fields(2))
      //teamMap.put (rec(0), rec(1))
    })
    teamMap
  }


  }