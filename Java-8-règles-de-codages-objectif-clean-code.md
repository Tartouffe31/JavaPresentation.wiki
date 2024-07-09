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
    dto.setFullName(user.getFirstName() + " " + user.getLastName());
     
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
    dto.setFullName(user.getFirstName() + " " + user.getLastName());
     
    return dto;
}
```
</td></tr></table>