# Lambda expression
Lambda expressions are replacing anonymous classes


<table><tr><th>Anonymous classe</th><th>Lambda</th></tr>
<tr>
<td>

```java
Button button = new Button();
button.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        System.out.println("");
    }
});
```

</td>
<td>

```java
Button button = new Button();
button.addActionListener(e -> System.out.println(""));
```

</td>
</tr>
</table>

# Functional Interface
<table><tr><th>Function</th><th>Predicate</th></tr>
<tr>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
     
    public UserDto toDto(){
        UserDto dto = new UserDto();
        dto.setName(getLastName());
        dto.setFullName(getFirstName() + " " + getLastName());
        return dto;
    }
}
 
Function<User, UserDto> toUserDto = user -> user.toDto();
 
//Pour appeler effectivement le toDto
toUserDto.apply(user);
```

</td>
<td>

```java
public class User{
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
Predicate<User> validUser = user -> user.isValid();
 
//Pour appeler effectivement le isValid
validUser.test(user);
```
</tr><tr><th>Consumer</th><th>Supplier</th></tr>
<tr>
</td>
<td>

```java
public class User{
     
    public void doStuff(){
        ...
    }
}
 
Consumer<User> doStuff = user -> user.doStuff();
 
//Pour appeler effectivement le doStuff
doStuff.accept(user);
```

</td>
<td>

```java
public class User{
     
    public User(){
        super();
    }
}
 
Supplier<User> newUser = () -> new User();
 
//Pour appeler effectivement le new User
newUser.get();
```

</td>
</tr>
</table>

# '::' double colon operator for method reference
This operator "transform" a method call into a lambda expression, it's a method reference.  
A method reference can be done various ways depending on the context.

## Method reference via types
<table>
<tr>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                // This lambda can be replaced
                .filter(user -> user.isValid())
                .collect(Collectors.toList());
    }
}
```

</td>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                    // By this method reference
                    .filter(User::isValid)
                    .collect(Collectors.toList());
    }
}
```

</td>
</tr>
</table>

## Method reference via static method
<table>
<tr>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class UserUtility{
 
    public static UserDto toDto(User user){
        UserDto dto = new UserDto();
        dto.setName(user.getLastName());
        dto.setFullName(user.getFirstName() + " " + user.getLastName());
        return dto;
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                .filter(User::isValid)
                .collect(Collectors.toList());
    }
     
    private List<UserDto> getValidUserDto(){
        return getValidUsers().stream
                // This lambda can be replaced
                .map(validUser -> UserUtility.toDto(validUser))
                .collect(Collectors.toList());
    }
}
```

</td>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class UserUtility{
 
    public static UserDto toDto(User user){
        UserDto dto = new UserDto();
        dto.setName(user.getLastName());
        dto.setFullName(user.getFirstName() + " " + user.getLastName());
        return dto;
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                .filter(User::isValid)
                .collect(Collectors.toList());
    }
     
    private List<UserDto> getValidUserDto(){
        return getValidUsers().stream
                              // By this method reference
                              .map(UserUtility::toDto)
                              .collect(Collectors.toList());
    }
}
```

</td>
</tr>
</table>


## Method reference via an existing object
<table>
<tr>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class UserUtility{
 
    public static UserDto toDto(User user){
        UserDto dto = new UserDto();
        dto.setName(user.getLastName());
        dto.setFullName(user.getFirstName() + " " + user.getLastName());
        return dto;
    }
}
 
public class DB{
 
    public void store(UserDto dto){
        ...
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                .filter(User::isValid)
                .collect(Collectors.toList());
    }
     
    private List<UserDto> getValidUserDto(){
        return getValidUsers().stream
                .map(UserUtility::toDto)
                .collect(Collectors.toList());
    }
     
    public void storeIn(DB db){
        getValidUserDto().stream()
                         // This lambda can be replaced
                         .forEach(validUserDto -> db.store(validUserDto));
    }
}
```

</td>
<td>

```java
public class User{
    private String firstName;
    private String lastName;
    private boolean valid;
     
    public boolean isValid(){
        return valid;
    }
}
 
public class UserUtility{
 
    public static UserDto toDto(User user){
        UserDto dto = new UserDto();
        dto.setName(user.getLastName());
        dto.setFullName(user.getFirstName() + " " + user.getLastName());
        return dto;
    }
}
 
public class DB{
 
    public void store(UserDto dto){
        ...
    }
}
 
public class Application{
    private List<User> users;
 
    private List<User> getValidUsers() {
        return users.stream()
                .filter(User::isValid)
                .collect(Collectors.toList());
    }
     
    private List<UserDto> getValidUserDto(){
        return getValidUsers().stream
                .map(UserUtility::toDto)
                .collect(Collectors.toList());
    }
     
    public void storeIn(DB db){
        getValidUserDto().stream()
                         // By this method reference
                         .forEach(db::store);
    }
}
```

</td>
</tr>
</table>