# Getting Started
Using JMH is easy!

## 1. Install Java JDK on your platform (Version 8+)  
**Using the terminal to install the JDK globally**  
  
**Mac OSX** with Homebrew*  
```
brew cask install java
```

**Linux**  
```
sudo apt-get install openjdk-8-jdk
```  

## OR 
### Download the Tar files and install manually  
**For Linux, Mac OSX and Windows**  
http://www.oracle.com/technetwork/java/javase/downloads/index.html

***

> Validate you have installed the JDK correctly by running the following in your terminal:
```
javac -version
```  

## 2. Installing maven

### Using the terminal to install maven globally
  
**Mac OSX** with Homebrew*  
```
brew install maven
```

**Linux**  
```
sudo apt-get install maven
```  

### Local install using the maven package  
  
**Mac OSX, Linux & Windows**  
  
You can just download and unpack maven into your project folder, either run the `mvn` from within the `/bin/` directory of the package or add a PATH variable/alias so that you can use the `mvn` command easily  
**Maven Package Download:** http://maven.apache.org/download.cgi  
**Install Instructions:** https://maven.apache.org/install.html

## 3. Compile benchmarks  
**Run:**  
```
mvn clean install
```  
**This will generate a benchmarks.jar in: /target**

## 4. Run the benchmarks  
**Run the following command**
```
java -jar target/benchmarks.jar
```
Enable JSON output by adding the --json flag to your command or run:  
```
java -jar benchmarks.jar -rf json
```

> You can export your benchmark to other formats, to see them run: `java -jar benchmarks.jar -lrf`

For more check out the wiki:
[Writing a benchmark](https://github.com/Reiss-Cashmore/java-microbenchmarking-harness-starter/wiki/Getting-Started)
[Useful Articles](https://github.com/Reiss-Cashmore/java-microbenchmarking-harness-starter/wiki/Useful-Articles)
[Visualising Benchmarks](https://github.com/Reiss-Cashmore/java-microbenchmarking-harness-starter/wiki/Visualising-Benchmarks)
[Benchmarking Decorators](https://github.com/Reiss-Cashmore/java-microbenchmarking-harness-starter/wiki/Benchmarking-Decorators)

# Writing a benchmark  

### Here is a simple example  

```
package org.benchmarking;

import java.util.concurrent.TimeUnit;
import java.util.*;
import org.openjdk.jmh.annotations.Benchmark;
import org.openjdk.jmh.annotations.BenchmarkMode;
import org.openjdk.jmh.annotations.Measurement;
import org.openjdk.jmh.annotations.Param;
import org.openjdk.jmh.annotations.Mode;
import org.openjdk.jmh.annotations.Scope;
import org.openjdk.jmh.annotations.State;
import org.openjdk.jmh.annotations.Warmup;

@BenchmarkMode(Mode.AverageTime)
@Warmup(iterations = 2, time = 750, timeUnit = TimeUnit.MILLISECONDS)
@Measurement(iterations = 3, time = 700, timeUnit = TimeUnit.MILLISECONDS)
public class SimpleBenchmark {


    // To pass parameters into your test functions you must define a class decorated with @State
    @State(Scope.Benchmark)
    public static class BenchmarkState {

        @Param({ "1", "2", "3", "4", "5"})
        int iterations;

        public void setUp() {
            // You can use this function to prepare/preprocess any variables that need to be maniuplated before they are passed to your test function
        }
    }

    @Benchmark
    public static double functionToBeBenchmarked(BenchmarkState _benchmarkState){

        double value = 4;
        int iterations = _benchmarkState.iterations;
        for (int i = 0; i < iterations; i++) {
            value = Math.pow(value, i);
        }
        return value;
    }

}
```

## Save your file:  
`src/main/java/org/benchmarking/SimpleBenchmark.java`




