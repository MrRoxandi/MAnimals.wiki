# Truffles

Read [module setup](Addon-Development) first. The example is compiled inside the host checkout. The callback decides whether a search succeeds; the behavior must handle both outcomes. The controller listener demonstrates how to override only a narrow case.

## Build script

```kotlin
plugins {
    id("manimals.kotlin")
    id("manimals.test")
    id("manimals.paper")
}

dependencies {
    compileOnly(project(":manimals-api"))
    testImplementation(project(":manimals-api"))
    testImplementation(libs.paper.api)
    testImplementation(libs.mockk)
}
```

## Module and controller

```kotlin
package truffles

import dev.roxandi.manimals.api.Animal
import dev.roxandi.manimals.api.AnimalModule
import dev.roxandi.manimals.api.BehaviorState
import dev.roxandi.manimals.api.BehaviorStateType
import dev.roxandi.manimals.api.BehaviorStatus
import dev.roxandi.manimals.api.ContentSnapshot
import dev.roxandi.manimals.api.ControllerResolveEvent
import dev.roxandi.manimals.api.MovementController
import dev.roxandi.manimals.api.NamespacedId
import dev.roxandi.manimals.api.Registries
import dev.roxandi.manimals.api.RideContext
import dev.roxandi.manimals.api.RideInput
import dev.roxandi.manimals.api.RideState
import dev.roxandi.manimals.api.Riding
import org.bukkit.entity.Mob
import org.bukkit.event.EventHandler
import org.bukkit.event.HandlerList
import org.bukkit.event.Listener
import org.bukkit.plugin.Plugin

private const val FLYING = "flying"

class TrufflesModule(
    private val riding: Riding,
    private val plugin: Plugin,
    private val findTruffle: (Animal, Mob) -> Boolean,
) : AnimalModule,
    BehaviorStateType,
    Listener {
    override val id = NamespacedId.of("truffles", "hunting")
    override val requires = setOf(NamespacedId.of("riding"))

    override fun onLoad(registries: Registries) {
        registries.behaviorStates.register(this)
    }

    override fun create(params: Map<String, String>): BehaviorState =
        object : BehaviorState {
            override fun onTick(
                animal: Animal,
                body: Mob,
            ): BehaviorStatus = if (findTruffle(animal, body)) BehaviorStatus.DONE else BehaviorStatus.FAILED
        }

    override fun onEnable(snapshot: ContentSnapshot) {
        // Keep the built-in controller id so flight restrictions and stamina still apply.
        riding.decorate(FLYING, decorator = ::WarFlightController)
        plugin.server.pluginManager.registerEvents(this, plugin)
    }

    override fun onDisable() {
        HandlerList.unregisterAll(this)
    }

    @EventHandler
    fun resolve(event: ControllerResolveEvent) {
        if (event.controller != null || event.situation != "air" || event.player == null) return
        if ("war_flight" in event.animal.traits) event.controller = FLYING
    }
}

class WarFlightController(
    private val delegate: MovementController,
) : MovementController {
    override fun step(
        state: RideState,
        input: RideInput,
        context: RideContext,
    ): RideState {
        val steering = if (input.sprint && !context.landing) input.copy(strafe = 0.0) else input
        return delegate.step(state, steering, context)
    }
}
```

## Verification examples

```kotlin
package truffles

import dev.roxandi.manimals.api.Animal
import dev.roxandi.manimals.api.BehaviorStateType
import dev.roxandi.manimals.api.BehaviorStatus
import dev.roxandi.manimals.api.ControllerResolveEvent
import dev.roxandi.manimals.api.MovementController
import dev.roxandi.manimals.api.NamespacedId
import dev.roxandi.manimals.api.Registries
import dev.roxandi.manimals.api.Registry
import dev.roxandi.manimals.api.RideContext
import dev.roxandi.manimals.api.RideInput
import dev.roxandi.manimals.api.RideState
import dev.roxandi.manimals.api.Riding
import io.mockk.every
import io.mockk.mockk
import io.mockk.slot
import io.mockk.verify
import org.bukkit.entity.Player
import org.bukkit.plugin.Plugin
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test

class TrufflesModuleTest {
    private val riding = mockk<Riding>()
    private val plugin = mockk<Plugin>(relaxed = true)
    private val module = TrufflesModule(riding, plugin) { animal, _ -> "sniffer" in animal.traits }

    @Test
    fun `a truffle search reports the host result to the behavior`() {
        val types = mockk<Registry<BehaviorStateType>>()
        val registries = mockk<Registries>()
        every { registries.behaviorStates } returns types
        val state = slot<BehaviorStateType>()
        every { types.register(capture(state), false) } returns Unit
        module.onLoad(registries)
        assertEquals(module.id, state.captured.id)
        val animal = mockk<Animal>()
        every { animal.traits } returnsMany listOf(setOf("sniffer"), emptySet())
        val hunt = state.captured.create(emptyMap())
        assertEquals(BehaviorStatus.DONE, hunt.onTick(animal, mockk()))
        assertEquals(BehaviorStatus.FAILED, hunt.onTick(animal, mockk()))
    }

    @Test
    fun `only a ridden war mount in air gets the override`() {
        val animal = mockk<Animal>()
        val rider = mockk<Player>()
        every { animal.traits } returns setOf("war_flight")

        fun resolve(
            situation: String,
            player: Player? = rider,
            prior: String? = null,
        ) = ControllerResolveEvent(animal, player, situation, prior).also(module::resolve).controller

        assertEquals("flying", resolve("air"))
        assertEquals("hover", resolve("air", prior = "hover"))
        assertEquals(null, resolve("ground"))
        assertEquals(null, resolve("air", null))
        every { animal.traits } returns emptySet()
        assertEquals(null, resolve("air"))
    }

    @Test
    fun `decoration holds heading on sprint but preserves landing`() {
        assertEquals("truffles:hunting", module.id.value)
        assertEquals(setOf(NamespacedId.of("riding")), module.requires)
        val wrapper = slot<(MovementController) -> MovementController>()
        every { riding.decorate("flying", 0, capture(wrapper)) } returns Unit
        module.onEnable(mockk())
        verify { plugin.server.pluginManager.registerEvents(module, plugin) }
        val controller = wrapper.captured(MovementController { state, input, _ -> state.copy(yaw = input.strafe) })
        val context = RideContext(0.3, emptyMap(), null, false, 0.1, 0.2, 5.0)
        val input = RideInput(strafe = 1.0, sprint = true)
        assertEquals(0.0, controller.step(RideState(), input, context).yaw)
        assertEquals(1.0, controller.step(RideState(), input.copy(sprint = false), context).yaw)
        assertEquals(1.0, controller.step(RideState(), input, context.copy(landing = true)).yaw)
        module.onDisable()
    }
}
```

---

[← API events](API-Events) · [Home](Home) · [Species Catalog →](Species-Catalog)
