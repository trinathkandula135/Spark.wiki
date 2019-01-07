val filePath= "/home/lakki/suntrust_hl.csv"

val stDF = sc.textFile(filePath)
val filterRDD=stRDD.map(rec=>(rec.split(",")(1),rec.split(",")(4),rec.split(",")(6),rec.split(",")(7)))

var nodeNames = scala.collection.mutable.Map[String,String]()
nodeNames = getNodeNamesInMap(filePath)

val bv = sc.broadcast(nodeNames)

def getNodeNamesInMap( filePath:String):scala.collection.mutable.Map[String,String]= {
    val teamMap = scala.collection.mutable.HashMap[String, String]()
    val stRDD = sc.textFile(filePath)
    val nodeRDD = stRDD.map(rec=>(rec.split(",")(1),rec.split(",")(4),rec.split(",")(7))).collect.toList
    nodeRDD.map(rec=>{
      teamMap.put(rec._1, rec._2+"_"+rec._3)
    })
    teamMap
}