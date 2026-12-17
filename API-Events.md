# API events

Paper event listeners and YAML behavior events are different interfaces. Use the Kotlin contracts below for listener code and [behavior events](Behavior#events) for state transitions. Check each declaration for cancellation and mutable fields; do not assume all notifications can veto an action.

| Workflow | Events |
|---|---|
| Reproduction | `AnimalBreedEvent`, `AnimalBirthEvent` |
| Relationships | `AnimalTameEvent`, `AnimalBondChangeEvent`, `AnimalTheftEvent` |
| Mounts | `AnimalMountEvent`, `AnimalDismountEvent`, `AnimalInputEvent`, `ControllerResolveEvent` |
| End of life | `AnimalDeathEvent` |

For a controller listener, preserve an existing selection and handle a missing player. See [Truffles](Truffles).

## Events

```kotlin
package dev.roxandi.manimals.api

import org.bukkit.Location
import org.bukkit.entity.Entity
import org.bukkit.event.Cancellable
import org.bukkit.event.Event
import org.bukkit.event.HandlerList

/**
 * The common part of every event about one animal. Concrete events extend [AnimalPreEvent] when they can be cancelled
 * or [AnimalPostEvent] when they cannot; they supply their own Bukkit handler list.
 */
public abstract class AnimalEvent(
    /** The animal the event is about. */
    public val animal: Animal,
) : Event(false)

/** An event published before a change; a handler may cancel it and keep the change from happening. */
public abstract class AnimalPreEvent(
    animal: Animal,
) : AnimalEvent(animal),
    Cancellable {
    private var cancelled: Boolean = false

    public override fun isCancelled(): Boolean = cancelled

    public override fun setCancelled(cancel: Boolean) {
        cancelled = cancel
    }
}

/** Non-cancellable event. Some, such as [ControllerResolveEvent], still accept a result from handlers. */
public abstract class AnimalPostEvent(
    animal: Animal,
) : AnimalEvent(animal)

/**
 * An animal died. It is published once, before the loot is rolled, and cannot be cancelled: the death has
 * already happened. A handler may read [animal] and change [cause] and [killer] for the loot providers.
 */
public class AnimalDeathEvent(
    animal: Animal,
    /** The reason of the death, one of [DeathCauses]. */
    public var cause: String,
    /** Who killed the animal, or null for a death without an attacker. */
    public val killer: Entity?,
    /** Where the animal died. */
    public val location: Location,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}
```

## ReproductionEvents

```kotlin
package dev.roxandi.manimals.api

import org.bukkit.Location
import org.bukkit.event.Cancellable
import org.bukkit.event.Event
import org.bukkit.event.HandlerList
import java.util.UUID

/** Before two animals conceive. Cancel to deny breeding, for example in a protected region. */
public class AnimalBreedEvent(
    public val dam: Animal,
    public val sire: Animal,
    public val location: Location,
    public val species: NamespacedId,
) : Event(),
    Cancellable {
    private var cancelled: Boolean = false

    override fun isCancelled(): Boolean = cancelled

    override fun setCancelled(cancel: Boolean) {
        cancelled = cancel
    }

    override fun getHandlers(): HandlerList = HANDLERS

    public companion object {
        private val HANDLERS: HandlerList = HandlerList()

        /** The Bukkit handler list for this event. */
        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLERS
    }
}

/** Birth or hatching of a conceived animal. */
public class AnimalBirthEvent(
    public val newborn: Animal,
    public val parents: Parents,
) : Event() {
    override fun getHandlers(): HandlerList = HANDLERS

    /** Before the animal is spawned. Extensions may replace inherited values or cancel the spawn. */
    public class Pre(
        public val species: NamespacedId,
        public val parents: Parents,
        public val location: Location,
        public var offspring: Offspring,
    ) : Event(),
        Cancellable {
        private var cancelled: Boolean = false

        override fun isCancelled(): Boolean = cancelled

        override fun setCancelled(cancel: Boolean) {
            cancelled = cancel
        }

        override fun getHandlers(): HandlerList = HANDLERS

        public companion object {
            private val HANDLERS: HandlerList = HandlerList()

            /** The Bukkit handler list for this event. */
            @JvmStatic
            public fun getHandlerList(): HandlerList = HANDLERS
        }
    }

    public companion object {
        private val HANDLERS: HandlerList = HandlerList()

        /** The Bukkit handler list for this event. */
        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLERS
    }
}

/** The imprint of a newborn. Ownership only applies to species which allow imprinting as a taming method. */
public data class Imprint(
    public val player: UUID,
    public val trust: Double,
    public val owner: Boolean,
)

/** Reproduction operations for plugins. Call on the thread that owns the participating animals. */
public interface Reproduction {
    /** Requests conception. [result] runs on the animals' owning thread after eligibility is checked. */
    public fun breed(
        first: Animal,
        second: Animal,
        result: (Boolean) -> Unit = {},
    )

    /** Sterilises an animal if it can breed and is not pregnant. */
    public fun castrate(animal: Animal): Boolean

    /** The imprint of [animal], if it hatched near a player. */
    public fun imprint(animal: Animal): Imprint?

    /** Hunger decay multiplier of a pregnant animal; one for all other animals. */
    public fun hungerMultiplier(animal: Animal): Double
}
```

## Riding

```kotlin
package dev.roxandi.manimals.api

import org.bukkit.entity.Player
import org.bukkit.entity.minecart.StorageMinecart
import org.bukkit.event.HandlerList
import java.util.UUID

/** A block occupied by the feet of a carrier. */
public data class Cell(
    public val x: Int,
    public val y: Int,
    public val z: Int,
)

/** Select a neighbouring cell on the entity thread, or null to stop. */
public fun interface Navigator {
    public fun next(
        start: Cell,
        goal: Cell,
        passable: (Cell) -> Boolean,
    ): Cell?
}

/** Absolute flight ceiling and stamina points spent per tick. */
public data class FlightSpec(
    public val maxHeight: Int = 220,
    public val staminaDrain: Double = 0.1,
    public val glide: Boolean = true,
    public val dive: Boolean = true,
)

/** Why a player may not sit on an animal; the key of the message `riding.<reason>`. */
public object RideReasons {
    public const val NOT_RIDEABLE: String = "not_rideable"
    public const val TOO_YOUNG: String = "too_young"
    public const val NOT_ALLOWED: String = "not_allowed"
    public const val NO_TRUST: String = "no_trust"
    public const val NO_SADDLE: String = "no_saddle"
    public const val FULL: String = "full"
    public const val REGION: String = "region"
    public const val CANCELLED: String = "cancelled"
}

/** What a rider asks for in one tick, from -1 to 1 on each axis. */
public data class RideInput(
    /** Forward is positive. */
    public val forward: Double = 0.0,
    /** Left is positive. */
    public val strafe: Double = 0.0,
    public val jump: Boolean = false,
    public val sprint: Boolean = false,
) {
    public companion object {
        public val NONE: RideInput = RideInput()
    }
}

/** How a mount moves: its speed in blocks per tick (negative backwards) and the heading in degrees. */
public data class RideState(
    public val speed: Double = 0.0,
    public val yaw: Double = 0.0,
    /** Null leaves vertical motion to vanilla gravity and jumping. */
    public val vertical: Double? = null,
)

/** What a controller knows in one tick. */
public data class RideContext(
    /** The top speed, the gene `speed`, in blocks per tick. */
    public val top: Double,
    /** The share of the top speed of each gait. */
    public val gaits: Map<String, Double>,
    /** The gait the input asks for now, or null to stand. */
    public val gait: String?,
    public val backwards: Boolean,
    /** How much the speed grows and shrinks in one tick. */
    public val accel: Double,
    public val brake: Double,
    /** The most the heading changes in one tick, in degrees. */
    public val turnRate: Double,
    /** The weight a harness pulls; 0 for none. */
    public val load: Double = 0.0,
    /** The gene `draft`: the strength of the pull. */
    public val draft: Double = 1.0,
    /** The heading a leash pulls to, in degrees, or null. */
    public val aim: Double? = null,
    public val flight: FlightSpec = FlightSpec(),
    public val grounded: Boolean = false,
    public val pitch: Double = 0.0,
    public val clearance: Double = Double.MAX_VALUE,
    public val landing: Boolean = false,
)

/** One way to move a mount: from its state, what the rider asks for and the context it gives the next state. */
public fun interface MovementController {
    public fun step(
        state: RideState,
        input: RideInput,
        context: RideContext,
    ): RideState
}

/** Riding of animals. Call it on the thread of the animal. */
@Suppress("TooManyFunctions")
public interface Riding {
    /** Override the species jump and gallop keys for this player. Null restores the species layout. */
    public fun layout(
        player: Player,
        gallop: String?,
        jump: String?,
    ) {}

    /** A successful feeding restores stamina. */
    public fun fed(animal: Animal) {}

    /** The player who steers [animal], or null. */
    public fun driver(animal: Animal): UUID?

    /** The seats of [animal] that are taken. */
    public fun riders(animal: Animal): List<UUID>

    /** The share 0…1 of the stamina that is left to the animal under a rider. */
    public fun stamina(animal: Animal): Double

    /** The reason [player] may not sit on [animal] now, one of [RideReasons], or null. */
    public fun check(
        animal: Animal,
        player: Player,
    ): String?

    /** Seats [player] on [animal]; the reason it did not happen, or null. */
    public fun mount(
        animal: Animal,
        player: Player,
    ): String?

    /** Takes everyone off [animal]. */
    public fun dismount(animal: Animal)

    /** Adds the controller [id]; a controller of the same id is replaced. */
    public fun register(
        id: String,
        controller: MovementController,
    )

    /**
     * Wraps the controller [id], whatever it is when it runs, like middleware: [decorator] gets the current one and
     * returns the one that replaces it. Lower [priority] wraps first, so the greater one has the last word.
     */
    public fun decorate(
        id: String,
        priority: Int = 0,
        decorator: (MovementController) -> MovementController,
    )

    /** The id of the controller that moves [animal] now,; null when it is not moved. */
    public fun controllerOf(animal: Animal): String?

    /** Couple a nearby chest minecart to a harness, or pass null to detach. Weight is per full stack. */
    public fun hitch(
        animal: Animal,
        cart: StorageMinecart?,
        stackWeight: Double,
    ): Boolean = false

    /** The weight that the harness of [animal] pulls. */
    public fun setLoad(
        animal: Animal,
        load: Double,
    )
}

/**
 * After all handlers run, a non-null [controller] takes precedence over the normal selection for [animal].
 * Leave it null to defer. [situation] is `ground`, `air`, `water`, `harness` or `leash`; [player] is the rider,
 * or null for a lead. Air can also mean a jump, so check the animal before selecting a flight controller.
 */
public class ControllerResolveEvent(
    animal: Animal,
    public val player: Player?,
    public val situation: String,
    public var controller: String? = null,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}

/** [player] is about to sit on [animal]. Cancel to keep them off. */
public class AnimalMountEvent(
    animal: Animal,
    public val player: Player,
) : AnimalPreEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}

/** [player] left [animal] or was thrown off it. */
public class AnimalDismountEvent(
    animal: Animal,
    public val player: Player,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}

/** The rider of [animal] changed what they ask for. */
public class AnimalInputEvent(
    animal: Animal,
    public val player: Player,
    public val input: RideInput,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}
```

## Taming

```kotlin
package dev.roxandi.manimals.api

import org.bukkit.entity.Player
import org.bukkit.event.HandlerList
import java.util.UUID

/** The names a species writes in `taming:`. */
public object TamingMethods {
    public const val FEEDING: String = "feeding"
    public const val BREAKING: String = "breaking"
    public const val IMPRINTING: String = "imprinting"
    public const val CAPTURE: String = "capture"
    public const val PURCHASE: String = "purchase"

    /** Every method, in the order of the docs. */
    public val ALL: List<String> = listOf(FEEDING, BREAKING, IMPRINTING, CAPTURE, PURCHASE)
}

/** Why the trust of a tamed animal changed. */
public object BondReasons {
    public const val TAMED: String = "tamed"
    public const val CARE: String = "care"
    public const val HIT: String = "hit"
    public const val HUNGER: String = "hunger"
    public const val ABSENCE: String = "absence"
    public const val FLED: String = "fled"
    public const val RELEASED: String = "released"
    public const val ADDON: String = "addon"
}

/** Taming and trust of animals. Call on the thread that owns the animal. */
public interface Taming {
    /** Compare and transfer a live bond. The new owner must pass the normal player limit. */
    public fun transfer(
        animal: Animal,
        previous: UUID,
        owner: UUID,
    ): Boolean = false

    /** The player the animal belongs to, or null for a wild animal. */
    public fun owner(animal: Animal): UUID?

    /** The trust of a tamed animal from 0 to 100; 0 for a wild one. */
    public fun trust(animal: Animal): Double

    /**
     * Tames [animal] for [player] by [method] with [trust] to start from. False when the species does not allow the
     * method, the animal is tamed already, or a handler of [AnimalTameEvent] cancelled it. `purchase` is for addons
     * that sell animals: the shop calls this after taking the money.
     */
    public fun tame(
        animal: Animal,
        player: UUID,
        method: String,
        trust: Double = 0.0,
    ): Boolean

    /** Tries to capture [animal] with a tool of [base] chance; [healthShare] is its health from 0 to 1. */
    public fun capture(
        animal: Animal,
        player: Player,
        base: Double,
        healthShare: Double,
    ): Boolean

    /** Adds [delta] to the trust of a tamed animal and returns the new value; a wild animal stays at 0. */
    public fun addTrust(
        animal: Animal,
        delta: Double,
        reason: String = BondReasons.ADDON,
    ): Double

    /** Makes the animal wild: the owner and the trust go, the genes and the journal stay. */
    public fun abandon(
        animal: Animal,
        reason: String = BondReasons.FLED,
    ): Boolean
}

/** [animal] is about to be tamed by [player]. Cancel to keep it wild. */
public class AnimalTameEvent(
    animal: Animal,
    public val player: UUID,
    public val method: String,
) : AnimalPreEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}

/** The trust of a tamed animal changed from [before] to [after]; [reason] is one of [BondReasons]. */
public class AnimalBondChangeEvent(
    animal: Animal,
    public val before: Double,
    public val after: Double,
    public val reason: String,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLER_LIST

    public companion object {
        @JvmField
        public val HANDLER_LIST: HandlerList = HandlerList()

        @JvmStatic
        public fun getHandlerList(): HandlerList = HANDLER_LIST
    }
}

/** Successful change of owner, after the bond has been written. */
public class AnimalOwnershipTransfer(
    animal: Animal,
    public val previous: UUID,
    public val owner: UUID,
) : AnimalPostEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLERS

    public companion object {
        private val HANDLERS = HandlerList()

        @JvmStatic public fun getHandlerList(): HandlerList = HANDLERS
    }
}

/** Cancellable attempt to lead an owned animal away without its passport. */
public class AnimalTheftEvent(
    animal: Animal,
    public val player: UUID,
) : AnimalPreEvent(animal) {
    override fun getHandlers(): HandlerList = HANDLERS

    public companion object {
        private val HANDLERS = HandlerList()

        @JvmStatic public fun getHandlerList(): HandlerList = HANDLERS
    }
}
```

---

[← API services](API-Services) · [Home](Home) · [Truffles →](Truffles)
