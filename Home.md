# Welcome to the MokaPot wiki!

## Implementation strategy: Features

The backend is organized in ```Features```. Every ```Action``` in the frontend calls a single ```Feature``` in the backend:

![Features Image](./images/features.PNG)

- ### Controller actions will contain the communication logic / the UI flow and ```only one feature per action```
- ### Features ```cannot be nested``` and ```cannot use Services```
- ### All Features, Units, Services and Domain Objects can use Helpers (helpers can be static eventually)

#### Example 1:

``` csharp
public ActionResult MakeEspresso()
{
    IEspressoFeature espressoFeature = new EspressoFeature();
    var isSuccess = espressoFeature.Execute();

    return RedirectToAction("Ready", new { isSuccess });
}
```

## Implementation strategy: Units

Every ```Feature``` will call one or more ```Units``` which will contain the implementation of the desired task. ```Features``` contain the minimum of logic necessary to handle the desired ```Units```:

![Units Image](./images/units.PNG)

- ### A Feature can use a single unit or multiple units
- ### Units ```cannot be nested```
- ### Only Units can use ```Services``` or ```Domain Objects``` (as per OOP/DDD)
- ### All Features, Units, Services and Domain Objects can use Helpers (helpers can be static eventually)

#### Example 2:

``` csharp
public class EspressoFeature : IEspressoFeature
{
    public bool Execute()
    {
        ISteamBlastUnit cleaningUnit = new SteamBlastUnit();
        var operationResult = cleaningUnit.Execute(9, 50);

        IEspressoUnit espressoUnit = new EspressoUnit();
        operationResult = operationResult && espressoUnit.Execute(6, 50);

        return operationResult;
    }
}
```

## Implementation strategy: Services

A ```Unit``` uses one or more ```Services``` to retrieve or persist data and one or more ```Domain Objects (entities)``` to modify the state. A ```Service``` contains the logic necessary to handle retrieve or persist data but cannot alter the state of a ```Domain Object```:

![Services Image](./images/Services.PNG)

- ### Units can use services and Domain objects
- ### ```Domain Objects (entities)```  cannot have access to any service

#### Example 3:

``` csharp
    public class EspressoUnit : IEspressoUnit
    {
        public UnitResult Execute(int coffeeGrams, int waterMl)
        {
            var coffeeMachine = new CoffeeMachine();    //DDD Domain Object (entity)
            if (coffeeMachine.IsClean)
            {
                coffeeMachine.SetCoffee(coffeeGrams);
                coffeeMachine.GetWater(waterMl);
            }

            bool ranSuccessfully = false;
            if (coffeeMachine.IsReadyForEspresso())
            {
                ICoffeeMachineService coffeeMachineService = new CoffeeMachineService();    //external service
                ranSuccessfully = coffeeMachineService.SetCoffee(coffeeMachine.CoffeeQty);
                ranSuccessfully = ranSuccessfully && coffeeMachineService.GetWater(coffeeMachine.WaterQty);
                ranSuccessfully = ranSuccessfully && coffeeMachineService.Run();
            }

            UnitResult operationResult = new UnitResult
            {
                IsSuccessful = ranSuccessfully,
                CoffeeMachine = coffeeMachine
            };

            return operationResult;
        }
    }

```

## Implementation strategy: Domain Objects (entities)

Regarding the Entities, I've adopted the DDD approach.
The Entity ```CoffeeMachineEntity``` contains the data and the related code to alter the state consistently. An Entity cannot reference any service or perform ```data-persistence``` operations. Entities are used inside the ```Unit``` classes only (see ```'Example 3'```).

#### Example 4:

``` csharp
    /// <summary>
    /// DDD object.
    /// </summary>
    public class CoffeeMachineEntity
    {
        public int CoffeeQty { get; set; }
        public int WaterQty { get; set; }
        public int BlastTime { get; set; }
        public bool IsClean { get; set; }

        public CoffeeMachineEntity()
        {
            IsClean = true;
        }

        public bool GetWater(int ml = 25)
        {
            bool result = ml <= 100;
            result = result && ml > 0;

            if (result)
            {
                WaterQty = ml;
            }

            return result;
        }

        ...
        
    }

```

## Full diagram:

![Services Image](./images/full_diagram.PNG)
