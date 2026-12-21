# arches-he-sysref-funcs

A small Arches extension app providing additional system reference functions for Arches-based projects. Designed for easy integration with Arches projects (Historic England context).

## Functions Provided

- **Generate Unique References**: ensures each resource has a unique, sequentially generated Primary Reference Number (PRN) and a valid Resource ID (UUID). See [functions/README.md](arches_he_sysref_funcs/functions/README.md) for configuration details.
- **Generate ResourceID** (Populate ResourceID, added in 1.1.0): ensures each resource's reference nodegroup contains a valid Resource ID (UUID), populating it from the resource instance ID if missing or invalid.

## Requirements

- Python 3.10+ (check the Arches Python requirements and match your Python version)
- Arches 7.6.28+

Some elements of this app are designed to work with Historic England's specific data model and may not be suitable for other projects without modification.

## Installing for Development

For development purposes, you can treat this app as a standard Arches project. Either use the instructions for developing an Arches project or use the arches-containers configuration included in this repository.

- **For development (standard):**

  ```bash
  pip install -e '/path/to/arches-he-sysref-funcs[dev]'
  ```

  This installs the app in editable mode, allowing you to make changes and see them reflected immediately without needing to reinstall.

- **For development using included arches-container configuration:**
  
  Clone the repository into your workspace using its default (hyphenated) directory name, `arches-he-sysref-funcs`, as the arches-containers configuration (arches-containers 1.1.2+) expects this format. If you previously cloned it into `arches_he_sysref_funcs`, rename the directory.

  ```bash
  git clone https://github.com/HistoricEngland/arches-he-sysref-funcs.git
  ```

  This repository includes an `arches-containers` project configuration, so you can import, activate, and start the system as follows:

  1. Ensure Docker is installed and running.
  2. Navigate to your workspace directory (the root where your projects and containers live).
  3. Import the arches-container project configuration:

     ```bash
     act import -p arches-he-sysref-funcs
     ```

  4. Activate the project:

     ```bash
     act activate -p arches-he-sysref-funcs
     ```

  5. Start the system:

     ```bash
     act up
     ```

  6. Once setup and webpack builds are complete, open a browser and navigate to `http://localhost:8002` or use `act view` in a terminal to open the project in your default browser.

  For more details, see the [arches-containers documentation](../arches-containers/readme.md).


## Using This App in Your Arches Project

Follow these steps to add `arches-he-sysref-funcs` to your Arches project:

### 1. Add to `your_project/pyproject.toml`

  Add the following to your `pyproject.toml` dependencies (in the `[project]` section):

  ```toml
  arches-he-sysref-funcs==1.1.0
  ```

  Example:

  ```toml
  dependencies = [
      "arches==7.6.28",
      "arches-he-sysref-funcs==1.1.0" ]
  ```

### 2. Update `your_project/your_project/settings.py`

Add the following to the appropriate locations:

```python
DATATYPE_LOCATIONS.append("arches_he_sysref_funcs.datatypes")
FUNCTION_LOCATIONS.append("arches_he_sysref_funcs.functions")
SEARCH_COMPONENT_LOCATIONS.append("arches_he_sysref_funcs.search_components")
```

Add to `INSTALLED_APPS` and `ARCHES_APPLICATIONS`:

```python
INSTALLED_APPS = (
    ...
    "your_project",
    "arches_he_sysref_funcs",
)
ARCHES_APPLICATIONS = ("arches_he_sysref_funcs",)
```

### 3. Update `your_project/your_project/urls.py`

Include the app's URLs (add project URLs before this):

```python
urlpatterns = [
    # ... your project urls ...
    path("", include("arches_he_sysref_funcs.urls")),
]
```

### 4. Run Database Migrations

Run the following command to apply any database migrations required by this app:

> if using the arches-containers, run this in the application container

```bash
python manage.py migrate
```

> When upgrading from an earlier version (e.g. 1.0.x to 1.1.0), re-run this command to register any newly added functions.

### 5. Install and Build Front-End Dependencies

From the directory containing your `your_project/package.json`:

> if using arches-containers, run this in the application container or restart the webpack

```bash
npm install
npm run build_development
```

### 6. Start Your Arches Project

```bash
python manage.py runserver
```

## Loading package for testing through the UI

To carry out testing through the UI, use the fixtures provided in the unit tests folder within the repo by running the [package load command](https://arches.readthedocs.io/en/stable/installing/projects-and-packages/#loading-a-package)

```bash
python manage.py packages -o load_package -s tests/fixtures/pkg
```

## License

This project is licensed under the GNU AGPLv3. See the LICENSE file for details.

---


For more information on deploying your Arches project, see the [Arches Deployment Guide](https://arches.readthedocs.io/en/stable/deployment/).
