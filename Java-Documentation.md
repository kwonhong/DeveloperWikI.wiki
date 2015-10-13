## Pattern & Matcher Example
- Pattern & Matcher class can be used to efficiently replace string. Also it is really great for manipulating string.
``` java

    public String replaceAll(String inputString, String patternString, String replacementString) {
        Pattern pattern = Pattern.compile(patternString);
        Matcher matcher = pattern.matcher(inputString);

        return matcher.replaceAll(replacementString);
    }

    public String replaceAll2(String inputString, String patternString, String replacementString) {
        Pattern pattern = Pattern.compile(patternString);
        Matcher matcher =  pattern.matcher(inputString);

        StringBuffer stringBuffer = new StringBuffer();
        while (matcher.find()) {
            matcher.appendReplacement(stringBuffer, replacementString);
        }
        matcher.appendTail(stringBuffer);
        return stringBuffer.toString();
    }

```

## Java Stream Examples
- Converting List to Set (Good for removing duplicates)
``` java
Set<Integer> set = Arrays.asList(1, 3, 4, 6).stream().collect(Collectors.toSet());
```

## Collection Initialization
``` java
// 1. Using Google Guava Library
Sets.newHashSet("a" ,"b");

// 2. Using Double brace initialization
new HashSet<String>() {{ // Anonymous Class + Static Initializer
    add("a");
    add("b");
}}; 
```

## Comparison
``` java
// 1. Comparing Integer (Java 7)
Integer.compare(5, 7);

```



