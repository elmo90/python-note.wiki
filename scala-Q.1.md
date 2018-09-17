    var input = "Coupang is the fastest growing comapny and continuing to gain growth momentum. Coupang is now conquering Korea".replace(".","")

    var input_split = input.split(" ")
    var map : Map[String,Int] = Map()

    for(word <- input_split){
      var key : String = (word.charAt(0).toString + word.charAt(word.length-1).toString).toLowerCase
      //println(key)
      var count : Integer = if(map.get(key).isDefined) map.get(key).get else 0

      count += 1
      map += (key -> count)
    }
    map.toSeq.sortWith(_._2 > _._2) foreach(x=> println(x._1,x._2))

