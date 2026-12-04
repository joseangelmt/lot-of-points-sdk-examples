# AGENTS.md - guide for AI coding agents

This repository contains the Lot Of Points software development kit (SDK) headers and example extensions for Lot Of Points
(lop), a Windows point cloud viewer and editor made by Digi21. Read this file before you change anything.

## Who you are helping

The user is probably a researcher who writes point cloud classification algorithms and does not know how to program. The
user wants to turn an algorithm into a lop command (a ribbon button) and perhaps publish it in the Lot Of Points extension
store. Follow section 8 ("How to help a non-programmer") for how to work with this user.

## 1. What an extension is

- An extension adds commands to lop. A command appears as a ribbon button when its declaration specifies `existing_tab_id`
  (for example, `lop.tab.classification`) or `new_tab_title`.
  The command can ask the user to click a point, query the points of a sphere, select points, or process whole clouds in
  square tiles (`process_tiles`) and change the classification of points.
- A classifier uses `process_tiles`. lop splits each chosen cloud into square tiles in the XY plane, calls the command's tile
  function once per tile with the point attributes as columns, and the function writes the new class of each point. lop
  records all changes of one call as one editing event that the user undoes with **Undo** on the title bar.
- A command runs inside the lop process on the user's computer, with the same permissions as lop. Treat every extension
  as code that can damage files.
- This repository shows two kinds of extension: a Python file (`.py`) and a native 64-bit Windows dynamic-link library
  (DLL, `.dll`) written in C++.
- This repository targets SDK version 0.8: `include/lop_sdk.h` defines `LOP_SDK_API_VERSION` as `LOP_SDK_MAKE_API_VERSION(0, 8)`.
  lop 1.0.32 and later load extensions built with SDK 0.8, 0.7 and 0.6. lop 1.0.31 loads only SDK 0.7 and 0.6 and does
  not load `lop_examples.dll` built from these headers (`README.md`). Ask the user which lop version is installed before
  building anything.

## 2. Authoritative sources

| Question | Authority |
|---|---|
| C interface, structures, limits, thread rules | `include/lop_sdk.h` (the comments are the specification) |
| C++ API | `include/lop/sdk.hpp` and `cpp/*.cpp` |
| Python API of commands | `python/*.py` (the `lop` module is built into lop; this repository has no copy of it) |
| Install folders, Settings pages, store publishing | The help pages below |
| The `lop.viewer` scripting API of the **Python** panel | Help page `python/referencia` |

Help pages (published in English at `https://www.digi21.net/en/Ayuda/lot-of-points/...`; the Spanish originals use `/es/`):

- Programming overview: `https://www.digi21.net/en/Ayuda/lot-of-points/programacion`
- Python: `.../programacion/python`, reference `.../programacion/python/referencia`, examples `.../programacion/python/ejemplos`
- C and C++: `.../programacion/c-cpp`, `.../c-cpp/instalar-y-comprobar`, `.../c-cpp/cpp`, `.../c-cpp/ejemplo-en-c`, reference `.../c-cpp/referencia`
- Extension manager: `.../lot-of-points/gestor-de-extensiones`
- Publish in the store: `.../programacion/publicar-en-la-tienda`

**The help pages describe an earlier SDK revision.** Their C reference says the DLL exports `lop_register_commands` and that
`LOP_SDK_API_VERSION` is `1`. Their Python reference declares commands with a function `def command(host)`. The headers and
examples in this repository use the entry point `lop_register_extension`, SDK 0.8, and commands written as classes derived
from `lop::Command` (C++) or `lop.Command` (Python). When the help pages and this repository disagree on the API, follow
this repository. The help pages stay valid for install folders, the Settings pages and publishing.

## 3. Choose a language (explain this decision to the user)

Ask first: "Does your algorithm use a machine learning library (scikit-learn, PyTorch, TensorFlow or similar) or any other
library besides numpy?"

| | Python (`.py`) | C or C++ DLL |
|---|---|---|
| Libraries | The interpreter embedded in lop is 64-bit CPython 3.13 with `numpy` and no `pip` (help page `python`). | Native 64-bit libraries: lop loads the dependency DLLs of your DLL from the DLL's own folder (`c-cpp/instalar-y-comprobar`). |
| Tools needed | A text editor and lop. | Visual Studio 2026 with the C++ desktop workload, and a CMake that has the `Visual Studio 18 2026` generator (the CMake installed with Visual Studio 2026 has it). |
| Edit and test cycle | Copy the file, restart lop. | Build, close lop, copy the DLL, start lop. |
| Style of the examples | Array operations over whole tile columns with numpy (`python/height_classifier.py`). | Loops over the points of a tile (`cpp/height_classifier.cpp`). |
| Examples here | `python/` | `cpp/` |

Decision rules:

1. The algorithm fits in numpy array operations (thresholds, grids, neighbourhoods, statistics, linear algebra): choose Python.
2. The algorithm needs a library that is not numpy, or needs speed that numpy cannot give: choose a C++ DLL.
3. The algorithm must run a trained model from a Python machine learning library: Python in lop cannot import that library,
   because the environment has no `pip` and ships only numpy. The sources document two options: (a) re-implement the
   inference in numpy, or (b) write a C++ DLL that uses a native inference library shipped as a DLL beside the extension.
   The sources do not say which native libraries work inside lop; build a small test before promising option (b).
4. The store also accepts .NET assemblies (`publicar-en-la-tienda`), but this repository and the help pages contain no .NET
   guide. Do not choose .NET unless the user already has Digi21 documentation for it.

Python note: Python commands are for classification, selection and viewer control. The **Python** panel in lop is a
separate feature that runs scripts with `lop.viewer`; it cannot register ribbon buttons (help page `python`).

## 4. Repository map

| Path | Purpose |
|---|---|
| `include/lop_sdk.h` | C interface (SDK 0.8). Every function and limit is documented in its comments. |
| `include/lop/sdk.hpp` | C++20 wrapper over `lop_sdk.h` (classes `lop::Command`, `lop::Host`, `lop::TaskHost`, `lop::TileOptions`). |
| `cpp/CMakeLists.txt` | Builds `lop_examples.dll` and the test program `camera_path_tests`. |
| `cpp/register.cpp` | Lists all commands and exports `lop_register_extension` with `LOP_SDK_EXTENSION`. Copy this for the registration. |
| `cpp/commands.hpp` | Declares the `declare_*` functions and the helper `editable_cloud_ids_with_original_point_indices`. |
| `cpp/remove_classification.cpp` | Smallest tile example: writes class 1 to every point. Start here to learn how to declare a command and assign classifications in a tile callback. |
| `cpp/height_classifier.cpp` | Classifier example to copy for a classification algorithm: parameters, tile overlap, a grid computed per tile, progress reporting, cancellation, concurrent tiles, class written per point. |
| `cpp/information.cpp` | Reads every open cloud without changing it (`read_only`) and logs statistics. Use it as the model for read-only analysis. |
| `cpp/point_data.cpp` | Interactive command: waits for the user's clicks with `co_await host().ask_cloud_point` and logs point attributes. |
| `cpp/select_object.cpp` | Interactive command: click a point, query a sphere with `points_in_sphere`, select points with `select_points`. |
| `cpp/points_panel.cpp` | Dockable panel and dialog declared with XAML (extension user interface). Not needed for a classifier. |
| `cpp/camera_path*.cpp`, `cpp/tests/` | Camera recording and playback, with tests that run without lop. Shows how to keep logic apart from lop calls. |
| `cpp/*_icon.h`, `cpp/icons/` | Icons embedded in the DLL, with PNG and SVG sources. |
| `cpp/third_party/nlohmann/` | JSON library used by the camera path commands. |
| `python/height_classifier.py` | Python height classifier written with numpy, with the same behaviour as the C++ command; copy it for a Python classifier. |
| `python/remove_classification.py` | Smallest Python tile example. |
| `python/information.py` | Read-only statistics with numpy; serial tiles update shared data without a lock. |
| `python/point_data.py`, `python/select_object.py` | Interactive commands with `async def on_start` and `await self.host.ask_cloud_point(...)`. |
| `python/points_panel.py` | Panel example. |
| `python/camera_path.py`, `camera_path_texts.py`, `camera_path_commands.py` | The first two are helper modules and the third is the command file; copy all three, plus the icons, together. |
| `python/tests/` | Tests of `camera_path.py` that run without lop (`python -I camera_path_tests.py`). |
| `python/*.png` | 32 x 32 pixel ribbon icons; each command file loads the PNG with the same base name. |
| `tools/png_to_header.ps1` | Writes a PNG as a C array in a header, for `lop_command::icon_png`. |
| `LICENSE` | MIT License. |

The C++ and Python commands with the same name behave the same. The examples contain Spanish and English text selected with
`lop.language == "es"` (Python) or the `spanish` argument (C++). A new extension can use English only.

## 5. Workflows

### 5.1 Run an example unchanged first (Python)

1. Copy `python/height_classifier.py` and `python/height_classifier.png` to `%AppData%\lop\commands`. Create the folder if it
   does not exist (help page `python`).
2. Restart lop. The help pages state that lop loads command files at startup.
3. Open a cloud that is editable (it has an edit log and original point indices; see section 6.3).
4. Open the **Point classification** tab (`lop.tab.classification`) and find **Classify by height (Python)** in the section
   **Python examples**.
5. In **Settings**, open the page of that section to change the parameters (cell side, maximum height, classes).
6. Click the button. Read progress in the **Background tasks** panel and messages in the **Output** panel.
7. Click **Undo** on the title bar to undo the classification.

### 5.2 Build and run the C++ examples

Requirements: Visual Studio 2026 with the C++ desktop workload, and a CMake that has the `Visual Studio 18 2026` generator
(the CMake installed with Visual Studio 2026 has it), for x64.

```powershell
cmake -S cpp -B build -G "Visual Studio 18 2026" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

The output is `build\Release\lop_examples.dll`. The `ctest` command runs `camera_path_tests`, which does not need lop.

1. Close lop. lop locks a loaded DLL (help page `instalar-y-comprobar`: "Close Lot Of Points before replacing a loaded DLL").
2. Copy `lop_examples.dll` to `%AppData%\lop\algorithms`. Create the folder if it does not exist. Copy the dependency DLLs
   of your extension to the same folder.
3. Start lop. Open **Settings**, select **Extensions**, and check that the extension and its commands are enabled.
4. Open a cloud and click the command button. Read **Output**.

lop loads DLLs from `%AppData%\lop\algorithms` first, then from the `algorithms` folder next to the lop executable, then
from the folders of the installed store extension versions, in alphabetical order (case-insensitive) inside each folder. lop keeps the first valid declaration of each command identifier.
Keep the DLL file name stable: lop identifies an extension by its file name and keeps its enabled state under that name.

### 5.3 Create a new classifier from the examples

Python:

1. Copy `python/height_classifier.py` to a new file name, for example `my_classifier.py`, and copy
   `python/height_classifier.png` to a PNG with the same base name (32 x 32 pixels, black artwork on a transparent background).
2. Change the command identifier, name, description, parameters and the function `classify_tile`.
3. Install the file as in 5.1.

C++:

1. Create a folder outside this repository with your `.cpp` file and a `CMakeLists.txt`. Copy the structure of
   `cpp/CMakeLists.txt`: `add_library(my_classifier SHARED ...)`, `target_include_directories(... <path to this repository>/include)`,
   `target_compile_features(... cxx_std_20)`, and `/utf-8` for MSVC.
2. Copy the registration pattern of `cpp/register.cpp` and the command class of `cpp/height_classifier.cpp`.
3. Build and install as in 5.2.

### 5.4 Iterate and diagnose

- Python: edit the file, copy it again, restart lop (documented in the help pages). `lop_sdk.h` states that lop loads every
  Python script again when the set of enabled scripts changes, so turning the extension off and on in **Settings** >
  **Extensions** may also reload an edited file. Test whether disabling and re-enabling the extension reloads the edited
  Python file before you use this procedure.
- C++: close lop, rebuild the extension DLL, copy the rebuilt DLL to `%AppData%\lop\algorithms`, and start lop.
- Messages from `host.log` and `task.log` (Python) or `host().log` and `task.log` (C++) appear in the **Output** panel.
  An exception that escapes a background task is logged there too (`sdk.hpp`, `run_background_work`).
- Loading problems appear in **Output** with the prefix `Extensions:` and the file path.
- If a DLL does not appear: check that it is 64-bit, that it exports `lop_register_extension` without name decoration
  (run `dumpbin /exports my.dll` in a Visual Studio developer prompt; `LOP_SDK_EXTENSION` handles this in C++), that
  registration returned `LOP_OK`, and that its dependency DLLs are in the same folder. Windows error 126 means a
  dependency is missing; error 193 means the architecture is wrong (help page `instalar-y-comprobar`).
- If the extension appears but the button does not: check the switches in **Settings** > **Extensions**, and the tab name
  in `existing_tab_id`. A command enabled in the manager is disabled in the ribbon while its `requirements` are not met.
- If `process_tiles` fails, read the reason in **Output**. Typical causes: a cloud is not open, the cloud lacks a requested
  attribute, or the cloud is not editable. If the cloud has no original point indices, close it, delete its cache folder
  and open the original file again to regenerate the level of detail (help page `instalar-y-comprobar`).

## 6. API essentials for a classifier

### 6.1 Register a command

Python (`python/remove_classification.py`, `python/height_classifier.py`):

```python
import lop

@lop.command("my-prefix.my_classifier", "My classifier",
             existing_tab_id="lop.tab.classification",     # or new_tab_title="My tab"; give exactly one
             ribbon_section="My algorithms",
             description="Text of the button tooltip.",
             icon="my_classifier.png",                      # 32 x 32 PNG, black on transparent, at most 1,048,576 bytes
             parameters=[lop.Parameter("cell_side_length_cloud_units", "Cell side", 2.0, 0.1, 100.0, unit="cloud units"),
                         lop.Parameter("ground_class", "Ground class", 2, 0, 255, type="integer")],
             requirements=lop.REQUIRES_EDITABLE_CLOUD)
class MyClassifierCommand(lop.Command):
    def on_start(self):
        # Read the parameter on the user interface thread before starting the background task.
        cell_side_length_cloud_units = self.host.parameter_value("cell_side_length_cloud_units")
        self.host.run_in_background("My classifier", lambda task: classify_editable_clouds(task, cell_side_length_cloud_units))
        self.finish()                                              # the background task keeps running
```

C++ (`cpp/remove_classification.cpp`, `cpp/register.cpp`):

```cpp
#include <lop/sdk.hpp>

class MyClassifierCommand final : public lop::Command
{
public:
    lop::Task<> on_start() override
    {
        auto const cell_side_length_cloud_units = host().parameter_value("cell_side_length_cloud_units");
        host().run_in_background("My classifier", [cell_side_length_cloud_units](lop::TaskHost& task) { classify_editable_clouds(task, cell_side_length_cloud_units); });
        finish();
        co_return;
    }
};

std::vector<lop::Declaration> declare_commands(std::string_view /*language*/)
{
    return { lop::declare<MyClassifierCommand>({
        .id = "my-prefix.my_classifier", .name = "My classifier",
        .existing_tab_id = "lop.tab.classification", .ribbon_section = "My algorithms",
        .description = "Text of the button tooltip.",
        .parameters = { { .id = "cell_side_length_cloud_units", .name = "Cell side", .default_value = 2.0, .minimum = 0.1, .maximum = 100.0, .unit = "cloud units" } },
        .requirements = LOP_REQUIRES_EDITABLE_CLOUD }) };
}

LOP_SDK_EXTENSION(declare_commands)    // exports lop_register_extension
```

Rules for declarations (`lop_sdk.h`, `lop_command`):

- `id`: ASCII letters, digits, `.`, `_` and `-`; unique across all extensions.
- Give exactly one of `existing_tab_id` and `new_tab_title`. The built-in tab identifiers are `lop.tab.view`, `lop.tab.draw`,
  `lop.tab.edit` and `lop.tab.classification`. A command with neither has no button.
- All commands of one extension that share a tab must use identical `new_tab_title` text, and commands that share a section
  must use identical `ribbon_section` text, in every language; otherwise lop shows one tab or section per spelling
  (comment in `cpp/register.cpp`).
- Parameter types: real, integer, boolean, file path (`LOP_PARAMETER_FILE_PATH`) and text (`LOP_PARAMETER_TEXT`). Limits include
  both endpoints. lop shows the parameters on a page of **Settings** and passes the values saved when the command starts.
- `requirements` combine `LOP_REQUIRES_OPEN_CLOUD`, `LOP_REQUIRES_VISIBLE_CLOUD` and `LOP_REQUIRES_EDITABLE_CLOUD`
  (`lop.REQUIRES_*` in Python). They enable the button only. They do not choose the clouds that `process_tiles` receives.
- A command that changes points needs `LOP_REQUIRES_EDITABLE_CLOUD` (an open cloud with an edit log and original point indices).

### 6.2 Process tiles and write classification

The command function starts a background task. The task chooses clouds, calls `process_tiles`, and logs a summary.

Python (assembled from `python/height_classifier.py` and `python/remove_classification.py`):

```python
import numpy as np
import lop

def classify_points(x, y, z, classification):
    """Return a uint8 classification array with one element per input point. Do not call lop."""
    ...

def process_tile(tile, result, host):
    if len(tile) == 0:
        return
    result.classification = classify_points(tile.x, tile.y, tile.z, tile.classification).astype(np.uint8)

def classify_editable_clouds(task, cell_side_length_cloud_units):
    clouds = task.clouds()
    if clouds is None:                      # None means cancelled
        return
    editable_cloud_ids = [c.cloud_id for c in clouds if c.editable and c.has_original_point_indices]
    if not editable_cloud_ids:
        task.log("No open cloud is both editable and supplied with original point indices.")
        return
    task.report_state("Classifying")
    options = lop.TileOptions(50.0, 10.0, concurrent=True, estimated_peak_bytes_per_point=8.0)   # core side length and overlap width, both in cloud units
    summary = task.process_tiles(editable_cloud_ids, options, process_tile)
    if summary is None:
        return
    task.log(f"{summary.reclassified_point_count} points changed class in {summary.changed_cloud_count} clouds.")
```

C++ (from `cpp/height_classifier.cpp`):

```cpp
void classify_editable_clouds(lop::TaskHost& task, double cell_side_length_cloud_units)
{
    auto const clouds = task.clouds();
    if (!clouds)
        return;                                              // std::nullopt means cancelled
    auto const cloud_ids = editable_cloud_ids_with_original_point_indices(task, *clouds, false);   // helper in cpp/register.cpp
    if (cloud_ids.empty())
        return;
    task.report_state("Classifying");
    auto const summary = task.process_tiles(cloud_ids,
        { .tile_core_side_length_cloud_units = 50.0, .tile_overlap_width_cloud_units = 10.0, .concurrent = true, .estimated_peak_bytes_per_point = 8.0 },
        [&](lop::Tile const& tile, lop::TileResult* const result, lop::TileHost const& host)
        {
            auto const classification = result->classification(tile);      // std::span<uint8_t>, starts with the current classes
            for (std::uint64_t tile_point_index = 0; tile_point_index < tile.point_count; ++tile_point_index)
            {
                classification[tile_point_index] = /* the class of the point, from tile.x[tile_point_index], tile.y[tile_point_index], ... */ 0;
                if (0 == (tile_point_index & 0xFFFF)) { if (host.cancelled()) return; host.report_tile_progress(double(tile_point_index) / double(tile.point_count)); }
            }
        });
    if (summary)
        task.log(std::format("{} points changed class.", summary->reclassified_point_count));
}
```

Tile contract (`lop_sdk.h`, `lop_tile_options`, `lop_tile`, `lop_tile_result`):

- Tiles are squares in the XY plane aligned to multiples of the core side, and span the full height of the cloud. The core
  side must be greater than 0 and at most 10,000,000 cloud units. The overlap width must be between 0 and 10,000,000 cloud
  units, both included. Cloud units are the coordinate units of the cloud.
- A tile contains its core points and the points within the overlap width around it. Use the overlap for neighbourhood
  computations. lop saves results only for points with `in_core` equal to 1.
- A tile contains no deleted points, and `classification` already includes confirmed edits. Isolation of points in the
  viewer limits the supplied points.
- Columns of a tile: `x`, `y`, `z`, `original_point_index`, `intensity` (16-bit, original scale), `classification`,
  `return_number` and `number_of_returns` (1 to 15, or 0 if the file has no value), `red`, `green`, `blue` (0 to 255, 0 if the
  cloud has no colour), `in_core`, `core_min`, `core_max`, `tile_index`, `tile_count`, `cloud_id`.
- Request extra columns with `required_extra_fields`: `LOP_FIELD_GPS_TIME` (`gps_time`), `LOP_FIELD_POINT_SOURCE_ID`
  (`point_source_id`) and, in SDK 0.8, `LOP_FIELD_CLASSIFICATION_FLAGS` (`classification_flags`). `process_tiles` fails if a cloud
  lacks a requested field; check `cloud.extra_fields` first. Without the request the column is null (`None` in Python).
- Result columns: `classification` (starts with the tile's classes) and `deleted` (starts with zeros; set an element to 1
  to delete that point). Classes are integers from 0 to 255.
- `point_order` is `LOP_ORDER_ORIGINAL_POINT_INDEX` (default) or `LOP_ORDER_SOURCE_AND_GPS_TIME` (requires both GPS time and
  point source ID).
- `read_only` passes `result = NULL` (`None` in Python) and lop does not record point edits; it requires neither an edit log nor original
  point indices. Use it for analysis and for writing analysis results to a separate file.
- `estimated_peak_bytes_per_point` is the peak memory that your tile function allocates per tile point. 0 means 1024 bytes.
  lop delays starting tile callbacks when their combined estimated memory would exceed the memory budget.
- Progress: call `host.report_tile_progress(fraction)` with a value from 0 to 1 inclusive. The **Background tasks** panel shows
  the fraction of processed tiles; `task.report_state(text)` changes the state text; `task.report_progress(fraction)` updates
  the overall progress fraction of the task.
- Cancellation: poll `host.cancelled()` inside the tile function and return when it is true (the C++ wrapper converts the
  return to `LOP_CANCELLED`). `task.process_tiles` returns `None` (Python) or `std::nullopt` (C++) when the user cancels, and
  lop discards the results of that call.
- A successful call that commits point changes records one editing event. `summary` has `reclassified_point_count`, `deleted_point_count`,
  `changed_cloud_count`. The counts are valid only on success. A failure to save can leave the change committed in some clouds.
- Failure: an exception in the tile function is logged in **Output** and makes `process_tiles` fail
  (`ProcessTilesFailed` in C++). A callback failure discards the provisional edits of the call.

Other functions of `lop::TaskHost` in `sdk.hpp`: `points_in_sphere`, `read_cloud_points` (reads the points of clouds in
blocks), `add_points`, `commit_point_changes`, `start_editing_event` and `end_editing_event` (group several calls into one
undoable event), `export_cloud`, `can_export_cloud`, `export_thinned_cloud`, `load_geopackage`, `set_class_name`, and
`get_extension_data_directory_path` (folder `%LOCALAPPDATA%\lop\extension-data\<extension id>` for files that do not belong to a
cloud).

Python calls that the examples in `python/` use: `lop.command`, `lop.Command`, `lop.Parameter`, `lop.TileOptions`,
`lop.REQUIRES_*`, `lop.language`, `lop.UNKNOWN_ORIGINAL_POINT_INDEX`; `self.host.parameter_value`, `run_in_background`, `log`,
`status`, `class_name`, `ask_cloud_point`, `points_in_sphere`, `select_points`, `self.finish()`; `task.clouds`, `log`,
`report_state`, `class_name`, `process_tiles`. No file in this repository shows the Python spelling of any other SDK
function (for example `add_points` or `read_cloud_points`). Verify the availability, name and signature of the Python function in lop, or ask Digi21.

### 6.3 Which clouds can be changed

`task.clouds()` returns the open clouds in **Layers** order (hidden clouds included). Each cloud has `cloud_id`, `name`,
`original_path`, `visible`, `remote`, `editable`, `has_original_point_indices`, `extra_fields`, `box_min`, `box_max`,
`crs_wkt` (coordinate reference system in Well-Known Text), `horizontal_unit_name`, `horizontal_metres_per_unit`,
`vertical_unit_name`, `vertical_metres_per_unit` and `vertical_axis_points_down`.

- A cloud accepts changes only when `editable` and `has_original_point_indices` are both true. The examples filter on both.
- `process_tiles` processes every cloud id you pass, including hidden clouds. Filter on `visible` if the algorithm must
  skip hidden clouds.
- Coordinates are world coordinates in the cloud's coordinate system. A metres-per-unit value of 0 means an angular unit or
  a local system. Convert thresholds given in metres with `horizontal_metres_per_unit` and `vertical_metres_per_unit`.
  `vertical_axis_points_down` means Z is a depth.
- `process_tiles` reserves the clouds until the call ends: the user cannot close them, and another task cannot edit them.

### 6.4 Interactive commands

Use `await self.host.ask_cloud_point(prompt)` (Python, `async def on_start`) or `co_await host().ask_cloud_point(prompt)` (C++,
`lop::Task<> on_start`) to wait for a click without blocking lop. The result is empty (`None`, `std::nullopt`) when the user
presses Esc. `points_in_sphere(center, radius)` is also awaited. Declare `LOP_REQUIRES_VISIBLE_CLOUD`, because a click needs
a visible cloud. `select_points(points, indices)` leaves a selection for the user to delete, classify or isolate from the
**Actions** tab. See `python/select_object.py` and `cpp/select_object.cpp`.

### 6.5 Classification codes

- `classification` is an 8-bit class from 0 to 255. The examples use class 1 as unclassified (`remove_classification`) and
  class 2 as ground (`height_classifier`, default `ground_class`). `lop_sdk.h` says lop shows either the user-defined class name
  or the localized name from the American Society for Photogrammetry and Remote Sensing (ASPRS) class table, but neither
  this repository nor the help pages list that table. Do not hard-code other class numbers from memory: ask the user which
  numbers the project uses, and let the user change them as parameters (`ground_class` in `height_classifier`).
- `host.class_name(code)` (Python) and `host().class_name(code)` (C++) return the name that lop shows for a class, or an
  empty string. The name is the user-defined name or the localized ASPRS name.
- In a cloud whose original file is LAS or LAZ with point formats 0 to 5, `classification` is the whole classification byte:
  the class is in bits 0 to 4 and the synthetic, key-point and withheld flags are in bits 5 to 7. A LAS file of formats 0 to
  5 cannot store classes above 31. For formats 6 to 10, `classification` is the 8-bit class and the flags are in
  `classification_flags` (SDK 0.8). E57, PTS, PTX and PCD clouds have no flags column.

## 7. Hard rules and pitfalls

Threading (`lop_sdk.h`, `sdk.hpp`):

1. lop calls `on_start` and the other command events on the user interface thread. The functions of the command host
   (`host.log`, `host.status`, `ask_cloud_point`, `select_points`, panel and camera functions) work only on that thread and never
   wait. Do not call them from a background task or from a thread that you create.
2. A computation that takes time runs in `run_in_background`. The task functions (`task.clouds`, `task.process_tiles`, and so on) may wait
   and may be called from the task thread and from threads that the task creates.
3. With `concurrent` enabled (`LOP_TILES_CONCURRENT`), lop may call the tile function from several threads at once, each with
   its own tile and result. Tile functions may modify their own result and local variables and must read shared data
   only. Protect any shared mutable state with a lock, or leave `concurrent` off (`python/information.py` uses serial tiles to
   update shared statistics without a lock).
4. The tile callbacks `report_tile_progress`, `cancelled` and `log` work from any thread while `process_tile` runs.
5. In C++, an exception thrown on a thread that you created must be caught on that thread (help page `c-cpp/cpp`). The
   wrapper catches exceptions that escape event handlers, tile functions and background tasks, and logs them in **Output**.
6. The raw C interface (`lop_sdk.h`) must never let an exception cross the interface.

Python and the Global Interpreter Lock (GIL): the help page `python/referencia` states that with `concurrent=True` the
tiles run on different threads and take turns executing Python under the GIL. Write the algorithm as numpy array
operations, as the Python examples do. The same page states that Python tile columns are read-only copies, and that
reading an existing column of a non-empty tile for the first time after the tile function has ended raises
`RuntimeError`. Read the columns that you need inside the tile function. The page documents this for the earlier Python
API; confirm it with a test before you rely on it.

Lifetimes:

- Do not keep a `lop::Tile`, `lop::TileResult`, `lop::TileHost` or a span of their columns after `process_tile` returns.
- `lop::Points` (from `points_in_sphere`) releases its memory when destroyed. A `Points` delivered to a command must be
  destroyed before the command ends; one delivered to a task must be destroyed before the task returns.
- In C++, `class_name` returns a `std::string` copy. In the raw C interface, the string of `class_name` is valid only until
  the task function (or, for a command host, `destroy`) returns.
- `points.complete` is false when some points did not load (an unreadable node, or no answer within two minutes). Check it
  before you treat a result as complete.

Data and files:

- A command changes points through `process_tiles` (or `commit_point_changes`). lop stores the changes as editing events
  that the user can undo. `export_cloud` writes a new file with the edits applied.
- Exporting a cloud from an extension (`export_cloud`) needs the `lop.exportacion` license, or a store extension whose manifest
  grants the export permission together with a cloud that the same task has edited (`lop_sdk.h`, `export_cloud`).
  Remote clouds also need the owner's export permission. Do not add an export feature without asking the user.
- A native extension is a 64-bit DLL. Do not build 32-bit.
- The DLL must be compiled with a header version that the installed lop accepts (see section 1). Do not edit `lop_sdk.h`
  or `sdk.hpp`.
- Keep commands cancellable: poll `cancelled()` periodically in point-processing loops and return when cancellation is requested. When the user closes lop with background
  tasks running and confirms the cancellation, lop requests cancellation of the tasks and waits at most 3 seconds for them
  to finish; tasks still running then end with the process.
- F1 on an active command opens `https://www.digi21.net/Ayuda/p/<command id>` (comment in `lop_sdk.h`). A page exists only if
  Digi21 published one for that identifier.

## 8. How to help a non-programmer

1. Explain every choice in plain words and say what it costs. Example: "Python needs no installation but cannot load
   scikit-learn. C++ requires Visual Studio and can use native libraries after their compatibility with lop has been tested."
2. Ask for the algorithm in the user's own terms before you write code: input attributes (height, intensity, returns,
   colour), neighbourhood size in metres, output classes, thresholds, and the expected result on one test cloud.
3. Run an example unchanged first (section 5.1). Check that the example button appears and that the command changes classifications on a test cloud.
4. Keep the user's algorithm separate from command registration, parameter reading, cloud selection, tile processing and logging. Write the algorithm as a pure function over arrays
   (`classify_points` in section 6.2) in its own file or section. Follow `height_classifier` for command registration, parameter reading, cloud selection, tile
   processing and logging. Test the function outside lop with synthetic arrays, as
   `python/tests/` and `cpp/tests/` do for the camera path model.
5. Work in small steps, each with a result the user can check: (a) the button appears, (b) the command logs the cloud
   names, (c) the command counts points without changing them (`read_only`), (d) the command writes classes on a small cloud,
   (e) the user compares the result with the reference classification and uses **Undo**.
6. Do not ask the user to edit C++ or Python by hand. Make the edit, run the build, copy the files, and tell the user
   which window to look at. Give the user absolute paths and exact button names.
7. Use a copy of the data when testing. A `process_tiles` call that commits point changes groups those changes into one undoable editing event, but a
   test on the only copy of a cloud is a risk.
8. Report build and runtime errors to the user in one sentence each, with the fix you applied. Do not paste long logs.
9. Expose thresholds as parameters (`lop.Parameter` / `lop::Parameter`), so the researcher can tune them in **Settings**
   without a rebuild.
10. Before publishing, ask the user to confirm the name, description, licence terms and who may receive the extension.

## 9. Publish in the store

Source: help page `publicar-en-la-tienda`. The store is at lotofpoints.xyz. Users install extensions from **Settings** >
**Store**. Digi21 approves each developer and reviews each version before publishing it.

1. Register as a developer. Sign in at `https://lotofpoints.xyz/DesarrolladoresExtensiones` (page footer: **Developers** >
   **Publish an extension**). Enter a public name and a prefix of 2 to 40 characters: lowercase letters and digits, with
   single hyphens between words, for example `my-lab`. The prefix starts your extension and module identifiers and cannot be changed. The prefixes `lop`, `digi21`,
   `digi3d`, `mdtopx`, `acopios`, `argos`, `tienda` and `studio`, and every prefix that starts with one of them followed by
   `-`, are reserved. Wait for Digi21 to approve the request. Only the user can do this step.
2. Create the extension in the developer portal. Its identifier is the prefix, a dot and a name (`my-lab.classifier`), at
   most 100 characters. Choose the program (Lot Of Points); this cannot be changed later. Add name, summary, description and
   instructions in Markdown (embedded HTML is shown as text), and an icon: a square PNG, JPEG, GIF or WebP of at least
   96 x 96 pixels and at most 5 mebibytes (MiB); 256 x 256 is recommended.
3. Choose an offer: free, purchase for one computer, floating-license purchase, rental, or trial. Paid offers need a module
   name `prefix.name`. Declare the same module in each paid command: `module` field of `lop_command` and
   `lop::Declaration`, `module` argument of `@lop.command`. lop shows and runs a command with a module only if a license for
   that module is activated on the computer. A command without a module needs no license.
4. Prepare the ZIP of one version:
   - Native `.dll` files that export the registration function, and their dependency DLLs, go at the ZIP root. Each root
     `.py` file is a command script.
   - Python helper modules go in a subfolder named specifically for your extension, because all extensions share `sys.path`
     and module names.
   - The ZIP cannot contain `__pycache__` folders, a root `manifiesto.jws`, paths with `..`, `\` or `:`, names ending in a dot or
     a space, or Windows device names such as `CON` or `NUL`.
   - Limits: 200 MiB for the ZIP, 5,000 entries (files and folders), 1 gibibyte (GiB) uncompressed. It must contain at least
     one `.dll` or `.py` file.
5. Submit the version for review on the extension page: version `major.minor.revision` (written `mayor.menor.revisión` in the help page),
   higher than every existing version; the minimum lop version (1.0.32 for an extension built with SDK 0.8); release notes in Markdown; the **Beta version** checkbox if it is a beta. Choose the ZIP and click
   **Upload and submit for review**. If the review rejects it, the page shows the reason and you can upload another ZIP.
6. Beta versions: the same version format, reviewed the same way, offered only to users who choose to receive betas.
   **Publish as stable version** on a published beta skips a new review. To give a beta to specific people only, publish it
   in a separate hidden extension.
7. Hidden extension: hide it in **Catalog visibility**; share it with per-recipient access codes (up to 100 unrevoked codes).
   Users enter a code in the **Store** panel with **Find with an access code**. A hidden extension has the same review.
8. After publication, lotofpoints.xyz signs a manifest with the hash of each file, and lop checks the signature and hashes
   of each installed version at every start. lop does not load a version whose files were modified, added or deleted.
   The help page does not mention code signing (Authenticode) of the DLL by the developer, so do not promise it.
   If Digi21 withdraws a version, the store stops delivering it and lop stops loading it.

The help page says that the ZIP DLLs export `lop_register_commands`, the registration function of SDK 0.2. lop 1.0.32
loads only DLLs that export `lop_register_extension`, the function that `LOP_SDK_EXTENSION` exports, and logs a warning in
**Output** for a DLL that exports only `lop_register_commands`.

Open point to confirm before the first upload: the help page says helper Python modules go in a subfolder with a name specific to your extension. It does not say how
  a command file imports from that subfolder. Install the ZIP from the store on a test computer and check the import.
