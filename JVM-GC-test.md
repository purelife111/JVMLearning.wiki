
`package JVMTest;`

`import java.util.ArrayList;`
`import java.util.List;`

`/**`
 `* -XX:+PrintGCDetails`
 `* jstat -gcutil 250 7`
 `* https://docs.oracle.com/javase/7/docs/technotes/tools/share/jstat.html`
 `* Column	Description`
 `* S0	Survivor space 0 utilization as a percentage of the space's current capacity.`
 `* S1	Survivor space 1 utilization as a percentage of the space's current capacity.`
 `* E	Eden space utilization as a percentage of the space's current capacity.`
 `* O	Old space utilization as a percentage of the space's current capacity.`
 `* P	Permanent space utilization as a percentage of the space's current capacity.`
 `* YGC	Number of young generation GC events.`
 `* YGCT	Young generation garbage collection time.`
 `* FGC	Number of full GC events.`
 `* FGCT	Full garbage collection time.`
 `* GCT	Total garbage collection time.`
 `*/`
`public class FullGCTest {`
    `static int size = 1024*1024*100; // MB`
    `static int loopTimes = 1000000000;`
    `static byte bArray[] ;`

    `public static void main(String[] args) {`
        `func1();`
    `}`

    `public static void func1(){`
        `for (int i = 0; i < loopTimes; i++) {`
            `bArray = new byte[size];`
        `}`
    `}`

    `public static void func2(){`
        `for (int i = 0; i < loopTimes; i++) {`
            `//bArray = new byte[size];`
        `}`
    `}`

    `public static void func3(){`
        `List<byte[]> bytes = new ArrayList<>();`
        `for (int i = 0; i < loopTimes; i++) {`
            `bArray = new byte[size];`
            `bytes.add(bArray);`
        `}`
    `}`

`}`
