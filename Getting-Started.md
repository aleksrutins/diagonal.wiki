To get started with Diagonal, start by adding the [JitPack](https://jitpack.io) repository to your root `build.gradle`:

```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```

Then, add the dependency to `TeamCode/build.gradle`:

```gradle
dependencies {
    ...
    implementation "com.github.aleksrutins:diagonal:0.2.3"
}
```
_(replacing `0.2.3` with the [version you want](https://github.com/aleksrutins/diagonal/tags))_

Now, create subassembly classes for your subassemblies; we use MyBlocks for our subassemblies, but anything implementing `com.rutins.aleks.diagonal.Subject` (the only requirement is an `exists` method) will work.

Next, create a diagnostics opmode base class; ours follows:
```kotlin
package org.firstinspires.ftc.teamcode.diagnostics

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode
import com.qualcomm.robotcore.util.RobotLog
import com.rutins.aleks.diagonal.Runner
import com.rutins.aleks.diagonal.Subject
import com.rutins.aleks.diagonal.Test
import com.rutins.aleks.diagonal.TestConstructor
import org.firstinspires.ftc.teamcode.DriveBase
import org.firstinspires.ftc.teamcode.LinearSlide
import org.firstinspires.ftc.teamcode.RobotConfig
import org.firstinspires.ftc.teamcode.diagnostics.tests.*
import org.firstinspires.ftc.teamcode.diagnostics.util.RobotLogger
import java.lang.Exception
import java.util.ArrayList
import kotlin.reflect.KFunction1

abstract class DiagnosticsOpMode(
        // What tests to run.
        vararg val tests: KFunction1<DiagnosticsOpMode, Pair<Class<out Any>, (Array<Subject>, Runner) -> Test>> = arrayOf(
                ::linearSlideTest
        )
) : LinearOpMode() {
    // Get all the subassemblies currently on the robot.
    open fun provides(): Array<Subject> = RobotConfig.allConnected().map { it }.toTypedArray()


    @Throws(InterruptedException::class)
    override fun runOpMode() {
        // this code is specific to our codebase; this just initializes all of our subassemblies.
        RobotConfig.initHardwareMaps(hardwareMap, gamepad1, gamepad2)
        RobotConfig.init()
        // end 16221-specific code

        // create a test runner with all the hardware and a logger
        val runner = Runner(tests.map { it(this) }.toTypedArray(), RobotLogger())
        RobotLog.i("16221 Diagnostics Opmode: Initialization complete.")
        telemetry.addLine("Initialized.")
        telemetry.update()
        waitForStart()
        if (opModeIsActive()) {
            RobotLog.i("16221 Diagnostics Opmode: Running all tests.")
            telemetry.addLine("Running tests. Please watch the log.")
            telemetry.update()
            runTests(runner)
        }
    }

    @Throws(InterruptedException::class)
    protected open fun runTests(runner: Runner) {
        runner.runAll(provides())
    }
}
```

Now, add a diagnostics opmode; the simplest one follows, and you can see more examples in [our robot controller](https://github.com/ManchesterMachineMakers/RobotController/search?q=DiagnosticsOpMode):
```kotlin
package org.firstinspires.ftc.teamcode

import com.qualcomm.robotcore.eventloop.opmode.TeleOp
import org.firstinspires.ftc.teamcode.diagnostics.DiagnosticsOpMode

@TeleOp(name = "Full Diagnostic")
class FullDiagnostic : DiagnosticsOpMode()
```

Now, download the [GUI](https://github.com/aleksrutins/diagonal-ui) for nice output; the only downloads right now are for Windows, but it's a Qt app and is runnable on other platforms. Connect your robot, enter the path to `adb`, and hit "Start Logcat". Now, when you run your diagnostic tests, you should see nice output on the screen. If you look in the `logcat`, it uses JSON messages to communicate with the GUI.