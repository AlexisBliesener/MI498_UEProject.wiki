## 1. File Organization

### One Responsibility per File
- One class per `.h` / `.cpp`
- Filenames must match class names exactly

```
WeaponSystem.h
WeaponSystem.cpp
```

---

## 2. Naming Conventions

### Classes, Structs, Enums
- PascalCase
- Unreal type prefixes

```cpp
AWeaponActor
UWeaponComponent
FWeaponStats
EWeaponFireMode
```

Avoid non-standard abbreviations.

---

### Functions
- PascalCase
- Verb-first

```cpp
ReloadWeapon();
CanFireWeapon();
ApplyDamage();
```

---

### Variables

#### Member Variables
- PascalCase
- Boolean prefixed with `b`

```cpp
float CurrentAmmo;
float MaxAmmo;

bool bIsReloading;
bool bHasLineOfSight;
```

#### Local Variables
- camelCase

```cpp
float reloadProgress;
int32 shotsRemaining;
```

---

## 3. Header File Structure 

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "WeaponActor.generated.h"

UCLASS()
class PROJECT_API AWeaponActor : public AActor
{
    GENERATED_BODY()

public:
    AWeaponActor();

    void FireWeapon();

protected:
    virtual void BeginPlay() override;

private:
    void ConsumeAmmo();

    UPROPERTY(EditDefaultsOnly, Category = "Weapon|Ammo")
    int32 MaxAmmo;

    int32 CurrentAmmo;
    bool bIsReloading;
};
```

### Ordering Rules
1. Public API
2. Protected 
3. Private helpers
4. Data

---

## 4. Formatting & Whitespace

### Braces 

```cpp
if (bIsReloading)
{
    return;
}
```

### Spacing
- One statement per line
- Blank lines separate logical blocks

```cpp
if (!HasAuthority())
{
    return;
}

ConsumeAmmo();
PlayFireEffects();
```

---

## 5. Const Correctness

```cpp
bool CanFireWeapon() const;
float GetReloadTime() const;
```

If a function does not modify state, it **must** be `const`.

---

## 6. Error Handling 

### Runtime Warnings and Errors

Whenever a failure is possible, add a check that logs a warning or error if the logic fails. The log message should clearly describe the issue, and the code should handle the situation gracefully to prevent crashes or undefined behavior.

```cpp
if (!IsValid(Target))
{
    UE_LOG(LogWeapon, Warning, TEXT("FireWeapon called with invalid Target"));
    return;
}
```

---

## 7. Logging

Use dedicated log categories.

```cpp
DECLARE_LOG_CATEGORY_EXTERN(LogWeapon, Log, All);
DEFINE_LOG_CATEGORY(LogWeapon);
```

Avoid `LogTemp` outside of quick experiments.

---

## 8. Includes & Dependencies

### Headers
- Forward declare over includes

---

## 9. Comments 

Comments should explain **why** the code exists, not **what** the code does. Good comments clarify intent, assumptions, and rationale for decisions.

---

### Where to Place Comments

1. **Top of Classes**
   - Summarize the purpose of the class, its role in the system, and any important invariants.
   - Include notes on relationships with other systems or special lifecycle considerations.

```cpp
// AWeaponActor handles firing, reloading, and ammo management for all projectile weapons.
// It assumes ownership by the player character and is network-replicated for multiplayer.
// This class should never exist without valid WeaponData assigned.
UCLASS()
class PROJECT_API AWeaponActor : public AActor
{
    GENERATED_BODY()
};
```

2. **Top of Functions**
   - Explain **what the function is intended to do**, **its inputs/outputs**, and any special side effects.
   - Note assumptions or preconditions if not obvious from the signature.

```cpp
// Fires the weapon at the current target.
// Precondition: Target must be valid and weapon must not be reloading.
// Handles ammo consumption and firing effects.
void FireWeapon();
```

3. **Logical Blocks in Functions**
   - Use comments to mark major steps or decision points within a function.

```cpp
void AWeaponActor::FireWeapon()
{
    // Prevent firing if the weapon is currently reloading
    if (bIsReloading)
    {
        return;
    }

    // Consume ammo and trigger network replication
    ConsumeAmmo();

    // Play firing VFX/SFX
    PlayFireEffects();
}
```

4. **Inline Comments**
   - Only for complex or non-obvious lines of code


```cpp
// Adjust spread based on player movement and stance
float FinalSpread = BaseSpread + (bIsMoving ? MovingPenalty : 0.0f);
```

---

