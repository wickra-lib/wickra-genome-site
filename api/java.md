# Java

The Java binding calls the C ABI through the Foreign Function & Memory API, so it
needs JDK 22 or later. Construct a `Genome` from a
JSON spec and drive it with `command(json) -> json`.

```xml
<!-- Maven Central -->
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-genome</artifactId>
  <version>0.2.4</version>
</dependency>
```

```java
import org.wickra.genome.Genome;

String spec =
    "{\"features\":[{\"kind\":\"price\",\"field\":\"close\"}],"
  + "\"symbols\":[\"AAA\",\"BBB\",\"CCC\"],"
  + "\"normalize\":\"z_score\",\"metric\":\"euclid\",\"seed\":24333}";

try (Genome g = new Genome(spec)) {
    g.command("{\"cmd\":\"build\",\"data\":{"
        + "\"AAA\":[{\"time\":0,\"open\":1,\"high\":1,\"low\":1,\"close\":1,\"volume\":0}],"
        + "\"BBB\":[{\"time\":0,\"open\":2,\"high\":2,\"low\":2,\"close\":2,\"volume\":0}],"
        + "\"CCC\":[{\"time\":0,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":0}]}}");
    String neighbours = g.command("{\"cmd\":\"similar\",\"symbol\":\"AAA\",\"k\":2}");
    System.out.println(neighbours);
}
```

## More

- [central.sonatype.com/artifact/org.wickra/wickra-genome](https://central.sonatype.com/artifact/org.wickra/wickra-genome)
- [Source & examples](https://github.com/wickra-lib/wickra-genome/tree/main/examples/java)
