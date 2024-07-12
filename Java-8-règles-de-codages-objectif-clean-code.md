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
            .filter(p -> !p.isDeleted()) //Naming this Lambda
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
//We can create a method in the Product class:
public boolean isNotDeleted(){
    return !deleted;
}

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
            .filter(Product::isNotDeleted) //Lambda named
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
            .collect(Collectors.toList());
}
```

</td></tr></table>

### Private methods
Lambda must be **one liners!**
<table><tr>
<td>

```java
public boolean isNotDeleted(){
    return !deleted;
}

public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            //Naming this lambda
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
//We can create a method in the current class:
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}

public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            //Lambda named
            .filter(this::orderWasCreatedDuringThePreviousYear)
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

</td></tr></table>

### Variables
<table><tr>
<td>

```java
private boolean orderWasCreatedDuringThePreviousYear(Order o){
    LocalDateTime creationDate = o.getCreationDate();
    return creation.isAfter(LocalDateTime.now().minusYears(1));
}
 
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    Map<Product, Integer> producCounts = orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear)
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            //Naming this lambda
            .filter(e -> e.getVAlue() >= 10)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            //Naming this lambda
            .filter(p -> !productRepo.getHiddenProductIds().contains(p.getId()))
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
 
//We can create variables in the current method:
public List<Product> getFrequentOrderedProduct(List<Order> orders){
    List<Long> hiddenProductIds = productRepo.getHiddenProductIds();
    Predicate<Product> productIsNotHidden = p -> !hiddenProductIds.contains(p.getId());
 
    Predicate<Entry<Product, Integer>> moreThanTenProduct = e -> e.getVAlue() >= 10;
 
    Map<Product, Integer> producCounts = orders.stream()
            .filter(this::orderWasCreatedDuringThePreviousYear)
            .flatMap(o -> o.getOrderLines.stream())
            .collect(Collectors.groupongBy(OrderLine::getProduct,
                                           Collectors.summingInt(OrderLine::getItemCount)))
 
    Stream<Product> frequentProductOverTheLastYear = productCounts.entryset()
            .stream()
            //Lambda named
            .filter(moreThanTenProduct)
            .map(Entry::getKey)
 
    return frequentProductOverTheLastYear
            .filter(Product::isNotDeleted)
            //Lambda named
            .filter(productIsNotHidden)
            .collect(Collectors.toList());
}
```

</td></tr></table>

### Enum is  Predicate
Given

```java
public class Service {
    private ServiceStatus status;
 
    public ServiceStatus getStatus(){
        return status;
    }
}

public Enum ServiceStatus{
    WAITING, RUNNING, STOPPED;
}
```

<table><tr>
<td>

```java
public static List<Service> getRunningServices(List<Service> services){
    return services.stream()
            //Naming this lambda
            .filter(s -> ServiceStatus.RUNING.equals(s.getStatus()))
            .collect(Collectors.toList());
}
```

</td>
<td>

```java
//We can make the enum implement Predicate
public Enum ServiceStatus implements Predicate<Service>{
    WAITING, RUNNING, STOPPED;
 
    public boolean test(Service s) {
        return this.equals(s.getStatus());
    }
}
 
public static List<Service> getRunningServices(List<Service> services){
    return services.stream()
            //Lambda named
            .filter(ServiceStatus.RUNNING)
            .collect(Collectors.toList());
}
 
public static List<Service> getWaitingOrStoppedServices(List<Service> services){
    return services.stream()
            .filter(ServiceStatus.WAITING.or(ServiceStatus.STOPPED))
            .collect(Collectors.toList());
}
```

</td></tr></table>

## 3° commandment: You shall use Optional.empty()
Instead of returning a null return an Optional.empty().
If we can't make it, at least encapsulate the returned value in Optional.ofNullable(object.getValue()).

## 4° commandment: You shall not have <s>nullable</s> Optional parameter
<table><tr>
<td>

Without Optional we call the method passing the object.

```java
public Integer getDiscountLine(Customer customer){
    return getApplicableDiscountPercentage(customer.getMemberCard());
}
 
private int getApplicableDiscountPercentage(Optional<MemberCard> memberCard) {
    if(memberCard.isEmpty()) {
        return 0;
    }
    if(memberCard.get().getFidelityPoint >= 100) {
        rreturn 10;
    }
    if(memberCard.get().getFidelityPoint >= 50) {
        rreturn 5;
    }
    return 0;
}
```

</td>
<td>

Manipulating Optional the process is reverse and we we call the method only if the object is present inside the Optional.

```java
public Integer getDiscountLine(Customer customer){
    return customer.getMemberCard()
            .map(memberCard -> getApplicableDiscountPercentage(memberCard))
            .orElse(0);
}
 
private int getApplicableDiscountPercentage(MemberCard memberCard) {
    if(memberCard.getFidelityPoint >= 100) {
        rreturn 10;
    }
    if(memberCard.getFidelityPoint >= 50) {
        rreturn 5;
    }
    return 0;
}
```

</td></tr></table>

## 5° commandment: You shall use Optional.orElseGet() for the alternative flows
<table><tr>
<td>

Without Optional we call the method passing the object.

```java
public UserDto getUserByName(String userName){
    Optional<UserDto> maybeAUser = db.getUser(userName);
    UserDto user = maybeAString.orElse(runIfEmpty(userName));
    return user;
}
 
//If the user is present inside the Optional another is still created
private String runIfEmpty(String userName){
    UserDto user = new UserDto(userName);
    db.create(user);
    return user;
}
```

</td>
<td>

```java
public UserDto getUserByName(String userName){
    Optional<UserDto> maybeAUser = db.getUser(userName);
    UserDto user = maybeAString.orElseGet(() -> runIfEmpty(userName));
    return user;
}
 
//If the user is present inside the Optional we never enter this method
private String runIfEmpty(String userName){
    UserDto user = new UserDto(userName);
    db.create(user);
    return user;
}
```

</td></tr></table>

## 6° commandment: You shall use Optional.orElse() for default values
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

## 7° commandment: You shall not inherit but delegate instead
<table><tr>
<td>

```java
public abstract class FileExporter {
    public File exportFile(String fileName) {
        File file = new File("export/" + fileName);
        try(Writer writer = new FileWriter(file)){
            writeContent(fileWriter);
        }
    }
     
    protected abstract void writeContent(Writer writer);
     
    public static main(String[] args){
        OrderExporterWriter orderExporterWriter = new OrderExporterWriter();
        UserExporterWriter userExporterWriter = new UserExporterWriter();
  
        orderExporterWriter.exportFile("order.txt");
        userExporterWriter.exportFile("user.txt");
    }
}
 
public class OrderExporter extends FileExporter {
    @Override
    protected void writeContent(Wtriter writer) {
        writer.write("Order");
    }
}
 
public class UserExporterWriter extends FileExporter {
    @Override
    protected void writeContent(Wtriter writer) {
        writer.write("User");
    }
}
```

</td>
<td>

```java
public class FileExporter {
    public File exportFile(String fileName, Consumer<Writer> contentWriter) {
        File file = new File("export/" + fileName);
        try(Writer writer = new FileWriter(file)){
            contentWriter.accept(fileWriter);
        }
    }
     
    public static main(String[] args){
        FileExporter fileExporter = new FileExporter();
        OrderExporterWriter orderExporterWriter = new OrderExporterWriter();
        UserExporterWriter userExporterWriter = new UserExporterWriter();
  
        fileExporter.exportFile("order.txt", orderExporterWriter::writeContent1);
        fileExporter.exportFile("user.txt", userExporterWriter::writeContent2);
    }
}
 
public class OrderExportWriter {
    protected void writeContent1(Wtriter writer) {
        writer.write("Order");
    }
}
 
public class UserExportWriter {
    protected void writeContent2(Wtriter writer) {
        writer.write("User");
    }
}
```

This way we can test each method unitarily and independently from each other. This allows to separate the logic from the encapsulating code.

</td></tr></table>

## 8° commandment: You shall not use switch case with default
<table><tr>
<td>

```java
public class Movie{
     
    public Enum Type{
        REGULAR, NEW_RELEASE, CHILDREN;
    }
    private Type type;
 
    public Movie(Type type){
        this.type = type;
    }
 
    public int computePrice(int loanDays){
        switch(type){
        case REGULAR:
            return loanDays + 1;
        case NEW_RELEASE:
            return loanDays * 2;
        case CHILDREN:
            return 5;
        default:
            break;
        }
    }
}
```

In this case as we add enum values we need to look for all the switch to manage those new cases.

</td>
<td>

```java
public abstract class Movie{
    public abstract int computePrice(int loanDays);
}
 
public RegularMovie extends Movie{
    public int computePrice(int loanDays){
        return loanDays + 1;
    }
}
 
public NewReleaseMovie extends Movie{
    public int computePrice(int loanDays){
        return loanDays * 2;
    }
}
 
public ChildrenMovie extends Movie{
    public int computePrice(int loanDays){
        return 5;
    }
}
```

With this solution we need manage the transition from swiNewReleaseMovie to RegularMovie.

</td></tr></table>
<table><tr>
<td>

```java
public class Movie{
     
    public Enum Type{
        REGULAR(loanDays -> loanDays + 1),
        NEW_RELEASE(loanDays -> loanDays * 2),
        CHILDREN(loanDays -> 5);
 
        private Function<Integer, Integer> priceAlgo;
 
        private Type(Function<Integer, Integer> priceAlgo){
            return this.priceAlgo = priceAlgo;
        }
 
        public int computePrice(Integer loanDays){
            return priceAlgo.apply(loanDays);
        }
    }
    private Type type;
 
    public Movie(Type type){
        this.type = type;
    }
 
    public int computePrice(int loanDays){
        type.computePrice(loanDays);
    }
}
```

We need to named those lambda.

</td>
<td>

```java
public class Movie{
     
    public Enum Type{
        REGULAR(MoviePriceService::computeRegularPrice),
        NEW_RELEASE(MoviePriceService::computeNewReleasePrice),
        CHILDREN(MoviePriceService::computeChildrenPrice);
 
        private Function<Integer, Integer> priceAlgo;
 
        private Type(Function<Integer, Integer> priceAlgo){
            return this.priceAlgo = priceAlgo;
        }
 
        public int computePrice(Integer loanDays){
            return priceAlgo.apply(loanDays);
        }
    }
    private Type type;
 
    public Movie(Type type){
        this.type = type;
    }
}
 
public class MoviePriceService{
 
    public static int computeRegularPrice(int loanDays){
        return loanDays + 1;
    }
 
    public static int computeNewReleasePrice(int loanDays){
        return loanDays * 2;
    }
 
    public static int computeChildrenPrice(int loanDays){
        return 5;
    }
}
```

</td></tr></table>

## 9° commandment: terminal operation are code smell
<table><tr>
<td>

if used to accumulate data:

```java
.forEach(e -> map.put(e.id, e)) => .collect(toMap())
.forEach(e -> adder.increment(e)) => .sum()
.ifPresent(e -> list.add(e)) => .flatMap(Optional::stream)
```

</td>
<td>
but it's OK to use them for external side effects:

```java
.forEach(m -> mailSender.send(m))
.ifPresent(e -> repo.store(e))
```

</td></tr></table>