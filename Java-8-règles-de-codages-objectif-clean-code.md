# Advantage
## Readability
<table><tr>
<td>

```java
public List<UserDto> mapValidUser(List<User> users){
    List<UserDto> dtos = new ArrayList<>();
     
    for (User user: users){
        if(user.isValid()){
            UserDto dto = toDto(user);
            dtos.add(dto);
        }
    }
    return dtos;
}
 
public UserDto toDto(User user){
    UserDto dto = new UserDto();
    dto.setName(user.getName());
    dto.setFullName(user.getFirstName()
                    + " " + 
                    user.getLastName());
     
    return dto;
}
```

</td>
<td>

```java
public List<UserDto> mapValidUser(List<User> users){
    return users.stream()
            .filter(User::isValid)
            .map(this::toDto)
            .collect(Collectors.toList);
}
 
public UserDto toDto(User user){
    UserDto dto = new UserDto();
    dto.setName(user.getName());
    dto.setFullName(user.getFirstName()
                    + " " +
                    user.getLastName());
     
    return dto;
}
```

</td></tr></table>

## Re-usability & Testability
<table><tr>
<td>

```java
public static List<Apple> getGreenApples(List<Apple> apples){
    List<Apple> result = new ArrayList<>();
     
    for (Apple apple : apples){
        if("Green".equals(apple.getColor()){
            result.add(apple);
        }
    }
 
    return result;
}
 
public static List<Apple> getRedApples(List<Apple> apples){
    List<Apple> result = new ArrayList<>();
     
    for (Apple apple : apples){
        if("Red".equals(apple.getColor()){
            result.add(apple);
        }
    }
 
    return result;
}
```

</td>
<td>

```java
public static List<Apple> filterApples(List<Apple> apples, Predicate<Apple> p) {
    return inventory.stream()
            .filter(p)
            .collect(Collectors.toList());
}
 
filterApples(inventory, Apple::isGreen);
filterApples(inventory, Apple::isRed);
```

</td></tr></table>

## NPE! No more!
<table><tr>
<td>

Here we have to test if the object is null before calling the method

```java
public Integer getDiscountLine(Customer customer){
    if (customer.getMemberCard() != null){
        return getApplicableDiscountPercentage(customer.getMemberCard());
    }
    return 0;
}
 
private int getApplicableDiscountPercentage(MemberCard memberCard) {
    if(memberCard.getFidelityPoint >= 100) {
        return 10;
    }
    if(memberCard.getFidelityPoint >= 50) {
        return 5;
    }
    return 0;
}
 
public Customer {
    private MemberCard memberCard;
 
    public MemberCard getMemberCard(){
        return memberCard;
    }
}
```

</td>
<td>

Here we call the method only if the object is present inside the Optional

```java
public Integer getDiscountLine(Customer customer){
    return customer.getMemberCard()
            .map(memberCard -> getApplicableDiscountPercentage(memberCard)
            .orElse(0);
}
 
private int getApplicableDiscountPercentage(MemberCard memberCard) {
    if(memberCard.getFidelityPoint >= 100) {
        return 10;
    }
    if(memberCard.getFidelityPoint >= 50) {
        return 5;
    }
    return 0;
}
 
public Customer {
    private MemberCard memberCard;
 
    public Optional<MemberCard> getMemberCard(){
        return Optional.ofNullable(memberCard);
    }
}
```

</td></tr></table>
At the same time this allow to reduce the cognitive complexity.

## Sonar "<s>Refactor this method to reduce its Cognitive Complexity from 62 to the 15 allowed</s>"
As seen earlier we can reduce the cognitive complexity thanks to Optionals. But the stream can help too:
<table><tr>
<td>

Cognitive Complexity 21!

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    List<Product> product = new ArrayList<>();
    Map<OrderLine, Integer> productCounts = new HashMap<>();
    for(Order order : orders){
        LocalDateTime creationDate = order.getCreationDate();
        if(creation.isAfter(LocalDateTime.now().minusYears(1))){
            List<OrderLine> orderLines = order.getOrderLines();
            for(OrderLine orderLine : orderLines){
                if(productCounts.containsKey(orderLine){
                    productCounts
                        .replace(orderLine,
                            productCounts.get(orderLine), 
                            productCounts.get(orderLine)
                            + orderLine.getItemCouunt());
                } else {
                    productCounts.put(orderLine, orderLine.getItemCount());
                }
            }
        }
    }
    Set<Entry<OrderLine, Integer>> entrySet = productCounts.entrySet();
    for(Entry<OrderLine, Integer> entry : entrySet){
        if(entry.getValue >= 10){
            OrderLine p = entry.getKey();
            if(!p.isDeleted()){
                if(!productRepo.getHiddenProductIds().contains(p.getId())){
                    product.add(p);
                }
            }
        }
    }
    return product;
}
```

</td>
<td>

No more Sonar warning

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    return orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                     Collectors.summingInt(OrderLine::getItemCount)))
            .entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
            .filter(p -> !p.isDeleted())
            .filter(p -> !productRepo.getHiddenProductIds()
                                     .contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td></tr></table>
As well as the lambda:
<table><tr>
<td>

In order to avoid building a string uselessly we check if the log level is correct(which is check again in the log method).

```java
if(LOGGER.isDebugEnabled()){
    LOGGER.debug("message" + variableToDisplay);
}
 
public void log(LogLevel level, Object message, Throwable t){
    if(level.ordinal() <= getLevel().ordinal()){
        String output = message == null ? null : message.toString();
        ...
}
```

</td>
<td>

Here the string is build at the messageSupplier.get() call.

```java
LOGGER.debug(() -> "message" + variableToDisplay);
 
public void log(LogLevel level, Supplier<String> messageSupplier, Throwable t){
    if(level.ordinal() <= getLevel().ordinal()){
        String output = message == null ? null : messageSupplier.get();
        ...
}
```

</td></tr></table>

# Traps
## Readability &#128578;
<table><tr>
<td>

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    return orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
            .entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
            .filter(p -> !p.isDeleted())
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

The biggest issue here is the fact that we can't tell the type of each line.

</td>
<td>

```java
private Map<Product, Integer> getProducCount(List<Order> orders){
    return orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear)
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)));
}
 
private Stram<Product> getFrequentProductOverTheLastYear(List<Order> orders){
    Predicate<Entry<Product, Integer>> moreThanTenProduct = e -> e.getVAlue() >= 10;
    return getProductCount(orders)
            .entryset()
            .stream()
            .filter(moreThanTenProduct)
            .map(Entry::getKey);
}
 
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    List<Long> hiddenProductIds = productRepo.getHiddenProductIds();
    Predicate<Product> productIsNotHidden = p -> !hiddenProductIds.contains(p.getId());
    return getFrequentProductsOverTheLastYear(oders)
            .filter(productIsNotHidden.and(Product::isNotDeleted))
            .collect(Collectors.toList());
}
 
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}
```

To arrive at this result we have applied the rules described below

</td></tr></table>

## "No nullable parameter" compliant code
An optional that can be empty only move the issue of "nullable parameter".
```java
public Integer getDiscountLine(Customer customer){
    return getApplicableDiscountPercentage(customer.getMemberCard());
}
 
private int getApplicableDiscountPercentage(Optional<MemberCard> memberCard) {
    if(memberCard.isEmpty()) {
        return 0;
    }
    ...
}
```

## Optional orElse for alternative flow
<table><tr>
<td>

```java
public static main(String[] args){
    Optional<String> maybeAString = Optional.of("FOO");
    String s = maybeAString.map(this::runIfPresent)
                .orElse(runIfEmpty());
    System.out.println(s);
}
 
private String runIfPresent(String s){
    System.out.println("run only if present");
    return s;
}
 
private String runIfEmpty(){
    System.out.println("run only if empty");
    return "EMPTY";
}
```

</td>
<td>

```java
public static main(String[] args){
    Optional<String> maybeAString = Optional.of("FOO");
    String s = maybeAString.map(this::runIfPresent)
                .orElseGet(this::runIfEmpty);
    System.out.println(s);
}
 
private String runIfPresent(String s){
    System.out.println("run only if present");
    return s;
}
 
private String runIfEmpty(){
    System.out.println("run only if empty");
    return "EMPTY";
}
```

</td></tr><tr><th>Result</th><th>Result</th></tr>
<tr>
<td>
run only if present<br>
run only if empty<br>
FOO
</td><td>
run only if present<br>
FOO
</td></tr></table>

# Clean code (The 10 commandments)
To avoid the traps described above, some rules need to be applied

## 1° commandment: You shall name every change of type
By extracting streams into variables or methods after a map, flatmap (or collect following map or flatmap), we create self explanatory code.
<table><tr>
<td>

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    return orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
            .entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
            .filter(p -> !p.isDeleted())
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct, Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(p -> !p.isDeleted())
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td></tr></table>

## 2° commandment: You shall name every lambda
There is multiple ways to name lambdas

### Object methods
<table><tr>
<td>

```java
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct, 
                                           Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(p -> !p.isDeleted())
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
//Pour cette lambda on peut créer une méthode dans la classe Product:
public boolean isNotDeleted(){
    return !deleted;
}
 
//Permet ainsi de remplacer la lambda par
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted) //Lambda nommé
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td></tr></table>

### Private methods
<table><tr>
<td>

```java
public boolean isNotDeleted(){
    return !deleted;
}

public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            //Pour nommer cette lambda
            .filter(o ->{
                LocalDateTime creationDate = o.getCreationDate();
                return creation.isAfter(LocalDateTime.now().minusYears(1));
            })
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
//Pour cette lambda on peut créer une méthode dans la classe actuelle:
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}
 
//Permet ainsi de remplacer la lambda par
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear) //Lambda nommé
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct, Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td></tr></table>

### Variables
<table><tr>
<td>

```java
//Pour cette lambda on peut créer une méthode dans la classe actuelle:
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}
 
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear)
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct, Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(e -> e.getVAlue() >= 10)//Pour nommer cette lambda
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))//Pour nommer cette lambda
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}
 
//Pour ces lambda on peut créer une variable (ou deux dans ce cas) dans la méthode actuelle:
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    List<Long> hiddenProductIds = productRepo.getHiddenProductIds();
    Predicate<Product> productIsNotHidden = p -> !hiddenProductIds.contains(p.getId());
 
    Predicate<Entry<Product, Integer>> moreThanTenProduct = e -> e.getVAlue() >= 10;
 
    Map<Product, Integer> producCounts = orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear)
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct, Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            .filter(moreThanTenProduct) //Lambda nommé
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            .filter(productIsNotHidden) //Lambda nommé
            .collect(Collectors.toList());
}
```

</td></tr></table>

## 3° commandment: You shall use Optional.empty()

## 4° commandment: You shall not have <s>nullable</s> Optional parameter

## 5° commandment: You shall use Optional.orElseGet() for the alternative flows

## 6° commandment: You shall use Optional.orElse() for default values

## 7° commandment: You shall not inherit but delegate instead

## 8° commandment: You shall not use switch case with default

## 9° commandment: terminal operation are code smell