# Part 1 - the Basics

AutoFixture is a testing library for .Net development.  It's most basic use-case is to provide a convenient way to create instances of types for use in testing.  For primitive types, this works very simply, e.g.
```csharp
var fixture = new Fixture();

var stringValue = fixture.Create<string>();

// using Freeze means the fixture will create a singleton value of this type
// and always return that value, irrespective of whether calling code uses Create 
// or Freeze
var stringValue2 = fixture.Freeze<string>();

var intValue = fixture.Create<int>();

var doubleValue = fixture.Create<double>();
```

Working with collections is also simple, e.g.
```csharp
var fixture = new Fixture();

// by default this creates a list with 3 values
// this can be customized 
var collectionValue = fixture.Create<List<string>>();

var arrayValue = fixture.Create<int[]>();
```

AutoFixture also has the ability to use constructors to create instances of a type.  Unlike several other "test data" libraries, which require public setters on properties, AutoFixture can also make use of constructors to create instances. If you have multiple constructors, then AutoFixture will use the first constructor with the most parameters that it finds.
```csharp
public class StringValue
{
    StringValue(string value)
    {
	    Value = value;
    }
    
    public Value { get; }
}

[Fact]
public void Can_create_complex_type()
{
	var fixture = new Fixture();
	var strValue = fixture.Create<StringValue>();
	Assert.NotNull(strValue);
}
```

This ability to use constructors turns out to be a critical design feature.  It allows AutoFixture to construct not just an instance, but actually an entire object graph.
```csharp
public class WrappedStringValue
{    
    public WrappedStringValue(StringValue value)
    {
        Value = value;
    }
    
    public StringValue Value { get; }
}

[Fact]
public void Can_create_object_graph()
{
	var fixture = new Fixture();
	var wrappedStringValue = fixture.Create<WrappedStringValue>();
	
	Assert.Multiple(
	    () => Assert.NotNull(wrappedStringValue),
	    () => Assert.IsType<WrappedStringValue>(wrappedStringValue)
	);
}
```

This is very similar to a dependency injection container, and provides the basis for simplifying tests.  When AutoFixture is extended, then we can create a very powerful system for use with testing.  

# Part 2 - Basic Customization

AutoFixture provides mechanisms for you to tell it how to build an object.  If your test requires a specific value, then this can be provided to the fixture 
```csharp
[Fact]
public void Can_register_a_specific_value()
{
	var fixture = new Fixture();
	
	// the fixture will only use this method to create instances of a StringValue
	fixture.Register(() => new StringValue("42"));

	var stringValue = fixture.Create<StringValue>();

	Assert.Equal("42", stringValue.Value);
}
```

You can also provide more sophisticated methods of creating a type.
# Part 3 - Customization with Mocks

Libraries are available that add customizations to AutoFixture, allowing it to create mocks (e.g. AutoFixture.AutoNSubstitute). If the Fixture does not know how to construct a type (usually an interface), then it can defer to a mocking library to create a mock.
```csharp
public class StringValueService
{
	StringValueService(ILogger<StringValueService> logger)
	{
		Logger = logger;
	}
	
	public ILogger<StringValueService> Logger { get; }
}

[Fact]
public void Can_create_mocks()
{
	var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());

        // NB: if we were using Moq, we'd need to freeze Mock<ILogger<StringValueService>>
	var loggerMock = fixture.Freeze<ILogger<StringValueService>>();
	var service = fixture.Create<StringValueService>();
	
	Assert.Multiple(
		() => Assert.NotNull(loggerMock),
		() => Assert.NotNull(service),
		() => Assert.IsAssignableFrom<ILogger<StringValueService>>(loggerMock),
		() => Assert.IsType<StringValueService>(service),
		() => Assert.Equal(loggerMock, service.Logger)
	);
}
```

# Part 4 - Customizations with Behaviours

The AutoFixture.Idioms NuGet package defines 2 sets of abstractions that can be extremely useful in testing. The IBehaviorExpectation interface allows us to define conditions that should provoke an exception to be thrown.  The NuGet package defines several commonly used expectations, such as the NullReferenceBehaviorExpectation, and EmptyGuidBehaviorExpectation.  These are combined with assertions (e.g. GuardClauseAssertion), which provide a convenient way of exercising the behavior expectations against a system under test.

When we combine this with a little bit of reflection, we can provide a simple and powerful way of writing a test.
```csharp
public static class TestHelpers
{
	public static void AssertConstructorThrowsOnNullArgs<T>()
	{
		// we add the mocking customization to allow the fixture to create
		// interfaces and abstract types
		var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		
		// guard clause assertion contains both the null reference behavior 
		// expectation and the empty guid behavior expectation
		var assertion = new GuardClauseAssertion(fixture);
		
		// get both public and private constructors
		var constructors = typeof(T).GetConstructors(
				BindingFlags.Public | 
				BindingFlags.NonPublic | 
				BindingFlags.Instance);
				
		assertion.Verify(constructors);
	}
}
```

Testing classes becomes trivial, e.g.

```csharp
[Fact]
public void Constructor_guards_against_invalid_parameters() =>
	TestHelpers.AssertConstructorThrowsOnNullArgs<StringValueService>();
```

The very nice thing about this test, apart from it's brevity, is that it will accommodate changes to constructor signatures and still work.

If we have a type that does more checking in the constructor, then we can extend the test to cover these scenarios, e.g.
```csharp
public class MyTestRepository
{
	private readonly string _connectionString;
	private readonly ILogger<MyTestRepository> _logger;
	
	public MyTestRepository(
		string connectionString, 
		ILogger<MyTestRepository> logger)
	{
		_connectionString = !string.IsNullOrWhitespace(connectionString)
			? connectionString
			: throw new ArgumentNullException(nameof(connectionString));
			
		_logger = logger ?? throw new ArgumentNullException(nameof(logger));
	}
}
```

This would be tested by:

```csharp

[Fact]
public void Constructor_guards_against_invalid_parameters()
{
	var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		
	// now we use expectations to test for null, empty strings and whitespace
	// strings
	var expectations = new CompositeBehaviorExpectation(
		new NullReferenceBehaviorExpectation(),
		new WhiteSpaceStringBehaviorExpectation(),
		new EmptyStringBehaviorExpectation());
		
	var assertion = new GuardClauseAssertion(fixture, expectations);

	var constructors = typeof(MyTestRepository).GetConstructors(
		BindingFlags.Public | 
		BindingFlags.NonPublic | 
		BindingFlags.Instance);
				
	assertion.Verify(constructors);
}
```

# Part 5 - Writing more Complicated Tests

It is quite typical that .Net developers think of unit tests as something that covers either a class or a method.  Most of the literature surrounding testing would implicitly and explicitly support this definition.  

My experiences has shown me that a more useful definition of a unit test is whether I can run the unit quickly.  In practice it means whether I can run the unit test entirely in-memory. The advantage of this definition is that I can now consider testing multiple classes together.  This gives us the potential to write more effective tests.  The disadvantage is that dealing with multiple classes can rapidly increase the amount of setup work required for the test.  At some point it will provide more value to use integration tests (e.g. with the Asp.Net Core test server), despite the slower test execution times.

Using AutoFixture however, does give us the ability to skip a lot of the manual setup that you might otherwise expect, and make writing unit tests that cover several classes a viable proposition. Consider the following example:

```csharp
public class UsersController : ApiController
{
	private readonly IUserService _userService;
	private readonly ILogger _logger;

	public UsersController(IUserService userService, ILogger logger)
	{
		_userService = userService ?? throw new ArgumentNullException(nameof(userService));
		_logger = logger ?? throw new ArgumentNullException(nameof(logger));
	}
	
	public async Task<string[]> GetUserNames()
	{
		return await _userService.GetAllUserNamesAsync();
	}
	
	public async Task<string> GetUserNameById(int? id)
	{
		ArgumentNullException.ThrowIfNull(id);
		return await _userService.GetUserNameAsync(id);
	}
}

public interface IUserService
{
	Task<string[]> GetAllUserNamesAsync();
	Task<string> GetUserNameAsync(int? id);
}

public class UserService : IUserService
{
	private readonly IUserRepository _userRepository;
	private readonly ILogger _logger;
	
	public UserService(IUserRepository userRepository, ILogger logger)
	{
		_userRepository = userRepository ?? throw new ArgumentNullException(nameof(userRepository));
		_logger = logger ?? throw new ArgumentNullException(nameof(logger));
	}
	
	public Task<string[]> GetAllUserNamesAsync()
	{
		return await _userRepository.GetAllAsync();
	}
	
	public Task<string> GetUserNameAsync(int? id)
	{
		return await _userRepository.GetAsync(id);
	}
}

public interface IUserRepository
{
	Task<string[]> GetAllAsync();
	Task<string> GetAsync(id);
}

public class UserRepository : IUserRepository
{
	private readonly string _connectionString;
	private readonly ILogger _logger;

	public UserRepository(string connectionString, ILogger logger)
	{
		_connectionString = !string.IsNullOrWhitespace(connectionString)
			? connectionString
			: throw new ArgumentNullException(nameof(connectionString));
			
		_logger = logger ?? throw new ArgumentNullException(nameof(logger));
	}
	
	public async Task<string[]> GetAllAsync()
	{
		// implementation ellided
	}
	
	public async Task<string> GetAsync(id)
	{
		// implementation ellided
	}
}
```
 
Normally you would expect to see unit tests written for each class, with mocks will being used to test interaction with other dependencies.
```csharp
public class UserRepositoryTests
{
}

public class UserServiceTests
{
}

public class UsersControllerTests
{
	[Fact]
	public async Task Can_fetch_all_usernames()
	{
		var loggerMock = Substitute.For<ILogger>();
		var userServiceMock = Substitute.For<IUserService>();
		var sut = new UsersController(userServiceMock, loggerMock);
		
		var actual = await sut.GetUserNames();
		
		// assertions ellided
	}
	
	[Fact]
	public void When_is_null_then_get_by_id_throws_exception()
	{
		var loggerMock = Substitute.For<ILogger>();
		var userServiceMock = Substitute.For<IUserService>();
		var sut = new UsersController(userServiceMock, loggerMock);
		int? nullId = null;
		Assert.ThrowsAsync<ArgumentNullException>(() => sut.GetUserNameById(nullId));
	}
}
```

We can use AutoFixture however, to reduce the amount of setup we need.  Firstly we can rely on AutoFixture to construct objects for us.  But using AutoFixture together with an auto-mocking customization, we can reduce a lot of setup boilerplate, and start relying on AutoFixture's ability to create entire object graphs.
```csharp
public class UsersControllerTests
{
	[Fact]
	public void When_is_null_then_get_by_id_throws_exception()
	{
		var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		
		// the fixture will automatically inject mock IUserService and ILogger
		// for us when creating the UsersController
		var sut = fixture.Freeze<UsersController>();
		int? nullId = null;
		
		Assert.ThrowsAsync<ArgumentNullException>(() => sut.GetUserNameById(nullId));
	}
}
```

One of the strengths of AutoFixture, is that we can tell it how to build things.  This makes it possible to start moving away from using mocks in our tests.  This means that our tests can be written to allow our system under test to interact with actual (production) implementations and fakes.

```csharp
public class FakeUserRepository : IUserRepository
{
	// implementation ellided
}
```

The test requires a little bit more work for setup, but is now able to exercise the interaction between the controller and the dependent service.  This makes our testing both more effective, and more robust. It is more effective because we are removing the use of mocks and instead testing classes in a combination that is being used in production.  We are not relying on mock setups to re-create some aspect of the production implementation, we are instead using the actual production implementation.  This turns out to be more robust as well, because changes in production implementations will be reflected in the tests.  Mocks do not need to be manually updated to keep up with changes to production implementations.

```csharp
public class UsersControllerTests
{
	[Fact]
	public async Task Can_fetch_all_usernames()
	{
		var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		
		// type relays tell the fixture to substitute another type when it
		// gets a request to create a specific type
		// in this case when we get a request for the IUserService, then supply
		// production implementation
		fixture.Customize(new TypeRelay(typeof(IUserService), typeof(UserService)));
		
		// we register an instance of the fake user repository with the fixture
		var fakeRepository = new FakeUserRepository();		
		fixture.Register<IUserRepository>(() => fakeRepository);
				
		// the fixture will use:
		// a mock for the logger
		// the fake repository
		// the production implementation of the user service
		var sut = fixture.Freeze<UsersController>();
		
		var actual = await sut.GetUserNames();
		
		// assertions ellided
	}
}
```

We've told the fixture how to create things, and supplied the fake repository.  By using a fake repository, we now have a single implementation that can be easily re-used across most testing scenarios (if not all scenarios).  This avoids having to create endless mock setups for every test, as now we only need to supply data for our fake repository.

```csharp
public class UsersControllerTests
{
	[Fact]
	public async Task Can_fetch_all_usernames()
	{
		var sut = CreateSut();
		
		var actual = await sut.GetUserNames();
		
		// assertions ellided
	}
	
	private UsersController CreateSut(params string[] userNames)
	{
		var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		fixture.Customize(new TypeRelay(typeof(IUserService), typeof(UserService)));
		var fakeRepository = new FakeUserRepository(userNames);		
		fixture.Register<IUserRepository>(() => fakeRepository);
		return fixture.Freeze<UsersController>();
	}
}
```

Note that this pushes us to make changes to our production code too.  In this example, using the interface IUserService is only really relevant if we need to mock the service for testing.  If we can restrict use of interfaces to only where we need multiple implementations, we have the chance to simplify both our production code and our test code, e.g.

``` csharp
public class UsersController : ApiController
{
	// use the concrete type instead of an interface
	private readonly UserService _userService;
	private readonly ILogger _logger;

	public UsersController(UserService userService, ILogger logger)
	{
		_userService = userService ?? throw new ArgumentNullException(nameof(userService));
		_logger = logger ?? throw new ArgumentNullException(nameof(logger));
	}
	
	public async Task<string[]> GetUserNames()
	{
		return await _userService.GetAllUserNamesAsync();
	}
	
	public async Task<string> GetUserNameById(int? id)
	{
		ArgumentNullException.ThrowIfNull(id);
		return await _userService.GetUserNameAsync(id);
	}
}
```

The tests for this start to simplify further:

```csharp
public class UsersControllerTests
{
	[Fact]
	public async Task Can_fetch_all_usernames()
	{
		var sut = CreateSut();
		
		var actual = await sut.GetUserNames();
		
		// assertions ellided
	}
	
	private UsersController CreateSut(params string[] userNames)
	{
		// now I only need to tell the fixture how to create the repository
		// it can work out how to create a UserService
		var fixture = new Fixture().Customize(new AutoNSubstituteCustomization());
		var fakeRepository = new FakeUserRepository(userNames);		
		fixture.Register<IUserRepository>(() => fakeRepository);
		return fixture.Freeze<UsersController>();
	}
}
```

