# Parking Manager System - Updated Project Structure

A comprehensive parking management system built with Java Swing and MySQL database, now organized with proper package structure.
<img width="982" height="689" alt="image" src="https://github.com/user-attachments/assets/0bec96de-a7a3-4a98-bdc4-27f28c8b4f65" />

## 📁 **New Project Structure**

```
parking manager/
├── src/                                    # Source directory
│   └── com/
│       └── parkingmanager/
│           ├── model/                      # Data Models
│           │   ├── ParkingSpot.java       # Parking spot entity
│           │   └── Vehicle.java           # Vehicle entity
│           │
│           ├── dao/                       # Data Access Objects
│           │   ├── ParkingSpotDAO.java    # Parking spot database operations
│           │   └── VehicleDAO.java        # Vehicle database operations
│           │
│           ├── service/                   # Business Logic Layer
│           │   └── ParkingService.java    # Service layer with business logic
│           │
│           ├── util/                      # Utilities
│           │   └── DatabaseConnection.java # Database connection utility
│           │
│           └── gui/                       # User Interface
│               └── ParkingManagerGUI.java # Main GUI application
│
├── build/                                 # Compiled classes (auto-created)
├── mysql-connector-j-9.4.0.jar          # MySQL JDBC driver
├── database_setup.sql                    # Database schema
├── config.properties                     # Configuration settings
├── run-source.bat                        # New build script for source structure
├── run.bat                               # Original build script (for root-level files)
└── README-Source.md                      # This documentation
```

## 🏗️ **Package Structure Benefits**

### **1. Organized Codebase**
- **com.parkingmanager.model** - Pure data entities with no business logic
- **com.parkingmanager.dao** - Database operations isolated from business logic
- **com.parkingmanager.service** - Business logic and coordination between layers
- **com.parkingmanager.util** - Shared utilities (database connections, etc.)
- **com.parkingmanager.gui** - User interface components

### **2. Better Maintainability**
- Clear separation of concerns
- Easy to locate and modify specific functionality
- Follows Java package naming conventions
- Scalable for larger applications

### **3. Professional Standards**
- Industry-standard project structure
- Ready for build tools (Maven, Gradle)
- Easy to integrate with IDEs
- Follows Java best practices

## **How to Run the Application**

### **Method 1: Using the Source Build Script (Recommended)**

1. **Navigate to project directory:**
   ```powershell
   cd "d:\My projects2\parking manager"
   ```

2. **Run the source build script:**
   ```powershell
   .\run-source.bat
   ```

This script will:
- Compile all Java files from the `src/` directory with proper package structure
- Create a `build/` directory with compiled classes
- Run the application with correct classpath

### **Method 2: Manual Compilation**

1. **Compile with packages:**
   ```powershell
   javac -cp ".;mysql-connector-j-9.4.0.jar" -d build src/com/parkingmanager/model/*.java src/com/parkingmanager/util/*.java src/com/parkingmanager/dao/*.java src/com/parkingmanager/service/*.java src/com/parkingmanager/gui/*.java
   ```

2. **Run the application:**
   ```powershell
   java -cp "build;mysql-connector-j-9.4.0.jar" com.parkingmanager.gui.ParkingManagerGUI
   ```

### **Method 3: IDE Setup**

1. **Import project** into your IDE (IntelliJ IDEA, Eclipse, VS Code)
2. **Set source folder** to `src/`
3. **Add MySQL Connector JAR** to classpath
4. **Run** `com.parkingmanager.gui.ParkingManagerGUI`

##**Package Descriptions**

### **Model Layer (`com.parkingmanager.model`)**
- **ParkingSpot.java** - Entity representing parking spots with properties like number, type, availability, and rate
- **Vehicle.java** - Entity representing vehicles with license plate, type, parking duration, and fee calculation

### **Data Access Layer (`com.parkingmanager.dao`)**
- **ParkingSpotDAO.java** - CRUD operations for parking spots (create, read, update availability)
- **VehicleDAO.java** - CRUD operations for vehicles (create entries, checkout, get active vehicles)

### **Service Layer (`com.parkingmanager.service`)**
- **ParkingService.java** - Business logic coordinator that orchestrates operations between DAOs

### **Utility Layer (`com.parkingmanager.util`)**
- **DatabaseConnection.java** - Singleton database connection manager

### **GUI Layer (`com.parkingmanager.gui`)**
- **ParkingManagerGUI.java** - Swing-based user interface with tables, forms, and action handlers

## ⚡ **Key Improvements**

1. **Namespace Management** - No class name conflicts, clear imports
2. **Dependency Injection Ready** - Easy to swap implementations
3. **Testing Friendly** - Each layer can be unit tested independently
4. **Build Tool Ready** - Structure compatible with Maven/Gradle
5. **Enterprise Standards** - Follows Java EE/Spring conventions

## 🔧 **Prerequisites**

1. **Java Development Kit (JDK) 8 or higher**
2. **MySQL Server 5.7 or higher**
3. **MySQL Connector/J (already included: mysql-connector-j-9.4.0.jar)**

## 📋 **Setup Steps**

1. **Database Setup:**
   ```sql
   mysql -u root -p < database_setup.sql
   ```

2. **Update Database Credentials:**
   Edit `src/com/parkingmanager/util/DatabaseConnection.java`:
   ```java
   private static final String USER = "your_mysql_username";
   private static final String PASSWORD = "your_mysql_password";
   ```

3. **Build and Run:**
   ```powershell
   .\run-source.bat
   ```

## **Usage Features**

- **Park vehicles** - Select available spots and enter vehicle details
- **Calculate fees** - Automatic hourly rate calculation with minimum 1-hour charge
- **Real-time stats** - Available spots, occupied spots, total revenue
- **View data** - Tabular display of all spots and parked vehicles
- **Persistent storage** - All data saved to MySQL database

## **Troubleshooting**

1. **Package errors in IDE:**
   - Make sure `src/` is marked as source folder
   - Verify project structure matches package declarations

2. **Compilation errors:**
   - Ensure all packages are compiled in correct order
   - Use the provided build script for proper compilation

3. **ClassPath issues:**
   - MySQL JAR must be in classpath during both compilation and runtime
   - Use absolute paths if relative paths don't work

## **Migration from Old Structure**

If you were using the old flat structure:
1. Use `run-source.bat` instead of `run.bat`
2. Import statements now include full package names
3. Main class is now `com.parkingmanager.gui.ParkingManagerGUI`
4. All source files are in `src/com/parkingmanager/` subdirectories


This new structure provides a solid foundation for scaling the application and follows industry best practices for Java application development.
