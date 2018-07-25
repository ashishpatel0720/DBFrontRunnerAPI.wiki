@ResponceMapping annotation is used to map some url to a class or method.

In case of method it will directly bind that url to that function.

```java
 @RequestMapping(value="/topics", method=RequestMethod.GET)
    //if we haven't given 'method', it will handle all type of requests
    public List<Topic> getTopics(){
        try{
            return this.topicService.getAllTopics();
        }
        catch (Exception e){
            System.out.println(e.getMessage());

        }
        return null;
    }
```

But if we wanted to create some sub-urls inside a super-url we can do that as well

```java
@RestController    // This means that this class is a Controller
@RequestMapping(path="/user") // this is super-url
public class UserController {

	@Autowired //this will auto inject userRepository service once the object is created
	private UserRepository userRepository;

	@PostMapping // Map POST Requests
	public User addNewUser (@RequestBody User user) { //dependency injection
	    userRepository.save(user);
	    return user;
	}

	@GetMapping(path="/all")
	public @ResponseBody Iterable<User> getAllUsers() {
		// This returns a JSON or XML with the users
		return userRepository.findAll();
	}
``` 
for super-url we will us @RequestMapping(path="/user") but for sub-url we will use @GetMapping or @XXXMapping accordingly