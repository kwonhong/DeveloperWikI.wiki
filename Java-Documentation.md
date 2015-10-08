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