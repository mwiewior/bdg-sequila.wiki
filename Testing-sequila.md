Welcome to the bdg-sequila wiki!
```scala
import org.apache.spark.sql.SequilaSession
import org.biodatageeks.utils.SequilaRegister
val  ss = SequilaSession(spark)
SequilaRegister.register(ss)
val bamPath = "/Users/marek/git/forks/bdg-sequila/src/test/resources/NA12878.slice.bam"
 val tableNameBAM = "reads"
   ss.sql(s"DROP TABLE IF EXISTS ${tableNameBAM}")
   ss.sql(
     s"""
        |CREATE TABLE ${tableNameBAM}
        |USING org.biodatageeks.datasources.BAM.BAMDataSource
        |OPTIONS(path "${bamPath}")
        |
     """.stripMargin)
```