# Payments Automation Project

## Project Setup and Configuration

Follow the steps below to clone the repository, import the project into Eclipse, and configure the application to run successfully.

### 1. Clone the Repository

Open a terminal and execute the following command:

```bash
git clone https://github.com/CozevaQA/Payments.git
```

### 2. Import the Project into Eclipse

1. Open **Eclipse IDE**.
2. Navigate to **File → Import**.
3. Select **Existing Maven Projects**.
4. Click **Next**.
5. Browse to the cloned `Payments` repository location.
6. Select the project and click **Finish**.

### 3. Get the `data.properties` File Location

1. In Eclipse, navigate to the **config** folder.
2. Locate the `data.properties` file.
3. Right-click on `data.properties`.
4. Select **Properties** from the context menu.
5. In the Properties window, copy the complete **Location** path.
6. Keep this path handy, as it will be required in the next step.

### 4. Configure Program Arguments

1. In Eclipse, navigate to **Run → Run Configurations**.
2. Select the appropriate run configuration for the Payments project.
3. Open the **Arguments** tab.
4. Locate the **Program Arguments** text box.
5. Paste the previously copied `data.properties` file location into the Program Arguments field.
6. Click **Apply**.
7. Click **Run** to execute the project.

### 5. Run the Project

Once the configuration is complete, run the project using the Run button.


---

