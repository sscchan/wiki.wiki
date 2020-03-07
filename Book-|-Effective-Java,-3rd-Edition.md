## Chapter 7: Lambdas
### 42: Prefer Lambda to Anonymous Classes
Use Lambda:
```
Collection.sort(words, (s1, s2) -> Integer.compare(S1.length(), s2.length()));
```
Instead of Anonymous Class: 
```
Collection.sort(words, new Comparator<String() {
  public int compare (String 1, String S2) {
     return (Integer.compare(s1.length(), s2.length());
  }
});
```

* Lambda lack names and documentation. If the computation is not self-explanatory or exceeds a few lines, don't put it in a lambda.