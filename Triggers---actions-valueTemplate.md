## Value Template Structure
The valueTemplate is an object that contains key-value pairs. Each key represents a parameter, and the value is an object that defines the template, type, and optional checks for that parameter.

### Example Structure

```typescript
valueTemplate: {
  parameterName: {
    template: <value>,
    type: <type>,
    check: <check> // Optional
  },
  ...
}
```

### Parameters

- **template**: The default value or template for the parameter.
- **type**: The type of the parameter. It can be one of the following:
  - `string`
  - `number`
  - `cron`
- **check**: (Optional) A validation check for the parameter. It can be one of the following:
  - 

city


  - 

country



## Types

### String

A parameter of type `string` is expected to be a text value.

```typescript
valueTemplate: {
  city: {
    template: 'Nantes',
    type: 'string',
    check: 'city'
  },
  country: {
    template: 'FR',
    type: 'string',
    check: 'country'
  }
}
```

### Number

A parameter of type `number` is expected to be a numeric value.

```typescript
valueTemplate: {
  temperature: {
    template: 0,
    type: 'number'
  }
}
```

### Cron

A parameter of type `cron` is expected to be a cron expression.

```typescript
valueTemplate: {
  time: {
    template: '* * * * *',
    type: 'cron'
  }
}
```

## Checks

Checks are optional validations that can be applied to parameters. They ensure that the parameter values meet certain criteria.

### City

The 

city

 check ensures that the parameter value is a valid city name.

```typescript
valueTemplate: {
  city: {
    template: 'Nantes',
    type: 'string',
    check: 'city'
  }
}
```

### Country

The 

country

 check ensures that the parameter value is a valid country code.

```typescript
valueTemplate: {
  country: {
    template: 'FR',
    type: 'string',
    check: 'country'
  }
}
```

### Custom Checks

You can define custom checks as needed. For example, `idk` can be a custom validation.

```typescript
valueTemplate: {
  customParam: {
    template: 'customValue',
    type: 'string',
    check: 'idk'
  }
}
```

## Complete Example

Here is a complete example of a 

valueTemplate

 for a trigger template:

```typescript
const triggerLessTemplate = await prisma.triggerTemplate.create({
  data: {
    name: 'Less than temperature',
    provider: 'OpenWeatherMap',
    type: 'cron',
    trigFunc: 'lessThan',
    valueTemplate: {
      time: {
        template: '* * * * *',
        type: 'cron'
      },
      temperature: {
        template: 0,
        type: 'number'
      },
      city: {
        template: 'Nantes',
        type: 'string',
        check: 'city'
      },
      country: {
        template: 'FR',
        type: 'string',
        check: 'country'
      }
    }
  }
});
```

This example defines a trigger template with parameters for time, temperature, city, and country, each with their respective types and checks.