# Account Controller is for providing user explicit action to control/manage their account
## Dependency injection
```csharp
private readonly IUserService _userService;
    private readonly ISubscriptionService _subscriptionService;
    private readonly UserManager<User> _userManager;
    private readonly ILogger<AccountController> _logger;

    public AccountController(
        IUserService userService,
        ISubscriptionService subscriptionService,
        UserManager<User> userManager,
        ILogger<AccountController> logger)
    {
        _userService = userService;
        _subscriptionService = subscriptionService;
        _userManager = userManager;
        _logger = logger;
    }
```