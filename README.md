# Force Logger

**Open the app:** https://chakhno.github.io/force_logger/

Force Logger reads a PASCO Wireless Force Acceleration Sensor (PS-3202) over Bluetooth, straight from the browser. It removes the pull of the sensor's own weight as the sensor tilts. This is for a sensor fixed to a wrench or arm that turns about one axis, so the force reads zero whenever nothing pushes on it, at any tilt.

## What you need

- **Chrome or Edge** on Windows, Mac, ChromeOS or Android. Firefox, Safari and iPhones/iPads cannot use Bluetooth from a web page.
- Bluetooth switched on, and SPARKvue or Capstone closed while you use the sensor here.

## How to use it

1. **Sensor:** switch the sensor on, press **Connect sensor** and pick it from the list. Tick **Demo mode** to try the app without a sensor.
2. **Calibrate:** mount the sensor as it will be used, press **Start calibration** and hold it still for 2 s. Turn the wrench slowly through every angle it will reach, both ways, then press **Finish** and **Save**. The calibration is kept in the browser and loads every time you open the page. Calibrate again only if the sensor is mounted differently or something is added to it.
3. **Measure:** press **Start**. Leave the sensor still and unloaded for the first 1.5 s while it re-zeroes. Press **Stop** when done, then **Download CSV**.

**Resolution** (step 3) rounds force to 0.1 N, 0.01 N or 0.001 N in the readouts, the graph and the CSV. **Full** keeps every step the sensor makes, about 0.002 N. Calibration always uses full resolution.

## Working with the graph

- **Zoom:** scroll the mouse wheel. Over the time or force axis, the wheel zooms only that axis. Dragging along an axis stretches it. Pinch on a touch screen. The **+** and **−** buttons also zoom.
- **Pan** tool: drag to move around.
- **Zoom box** tool: drag a rectangle to zoom into it.
- **Scale to fit:** shows everything again. Double-clicking the graph does the same.
- **Point values:** hover over the graph to see the nearest point's time, force, raw force and tilt. With the **Coordinates** tool, click points to pin their values; click again to unpin.
- **Select** tool (or Shift-drag with any tool): pick a time range. The Analysis panel then shows the number of points, mean, minimum, maximum, standard deviation and area (impulse, N·s) for that range. With nothing selected, it uses the range in view.
- **Curve fit:** linear (with uncertainties), proportional, quadratic, cubic, exponential, power, inverse or sine, fitted to the selected range. The panel shows the parameters, R² and RMSE.
- **Table:** lists every point in the selection or view. Click a row to mark that point on the graph.
- **Show:** switch between force and raw force, either one alone, or tilt.
- **Saved runs:** **Show on graph** opens an earlier run for the same analysis.

To install it as an app with its own window, use **Install as app** in the page, or the install icon in the address bar. It updates itself whenever a new version is published here.

## Where data is kept

Calibrations and runs are stored in the browser on your computer (IndexedDB), not online. Clearing the browser's site data deletes them. Use **Export** on a calibration and **Download CSV** on runs to keep copies as files. **Import** loads a calibration file on another computer or browser.

## CSV columns

| Column | Meaning |
|---|---|
| `time_s` | seconds since the run started |
| `force_raw_N` | force as the sensor reports it |
| `tilt_deg` | tilt about the knob axis |
| `zero_at_tilt_N` | what the sensor reads at that tilt with nothing pushing (the calibration curve, plus the re-zero shift) |
| `force_N` | `force_raw_N − zero_at_tilt_N`: the force that is actually applied |
| `outside_calibrated_range` | 1 when the tilt is more than 5° beyond the calibrated range |
| `marker` | `M1`, `M2`… where you pressed Marker; `rezero` where you pressed Re-zero now |

## Notice

This project is independent and is not made, supported or endorsed by PASCO scientific. Its Bluetooth communication follows PASCO scientific's Python library (`pasco` on PyPI), which PASCO publishes for personal, non-commercial and educational use. Accordingly, this app may be used only for personal, non-commercial and educational purposes. PASCO's licence requires the following notice:

> Copyright (c) 2021 PASCO Scientific
>
> THIS SOURCE CODE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

PASCO, SPARKvue and Capstone are trademarks of PASCO scientific.
