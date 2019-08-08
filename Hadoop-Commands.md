$ proxy_on
$ brew install hadoop
$ type hadoop
/usr/local/sbin/hadoop
$ hadoop com.sun.tools.javac.Main WordCount.java
$ hadoop fs -ls /user/joe/wordcount/input/
$ hadoop jar target/MapReduceTutorial.jar  com.hadoop.training.examples.wordcount.WC  /tmp/input  /tmp/output