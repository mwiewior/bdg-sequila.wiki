Welcome to the bdg-sequila wiki!
```bash
#local testing
#cleanup
rm -rf ~/.ivy2/cache/org.biodatageeks/bdg-sequila_2.11/*
rm -rf ~/.ivy2/jars/org.biodatageeks_bdg-sequila_2.11*
spark-shell --master=local[2] --driver-memory=4g --packages org.biodatageeks:bdg-sequila_2.11:0.4.1-SNAPSHOT --repositories https://zsibio.ii.pw.edu.pl/nexus/repository/maven-snapshots/ -v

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