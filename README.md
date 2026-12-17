<h1 align="center">OpenStud Driver</h1>

<p align="center">
  <a href="https://github.com/matypist/openstud_driver/releases/latest">
    <img src="https://img.shields.io/github/v/tag/matypist/openstud_driver" alt="GitHub tag" />
  </a>
  <a href="https://www.jitpack.io/#matypist/openstud_driver">
    <img src="https://www.jitpack.io/v/matypist/openstud_driver.svg" alt="JitPack" />
  </a>
  <a href="https://www.gnu.org/licenses/gpl-3.0">
    <img src="https://img.shields.io/badge/License-GPL%20v3-blue.svg" alt="License: GPL v3" />
  </a>
</p>

<p align="center">
  An <b>unofficial</b>, thread-safe, and Android-friendly Java library to interact with Sapienza University of Rome's <b>Infostud 2.0</b> platform.
</p>

OpenStud Driver powers [**OpenStud+**](https://github.com/matypist/openstud_client) and provides a clean Java API to retrieve student records, manage exam reservations, check tuition payments, and fetch university news and events.

> Built for **Java 8+** and compatible with Android projects (no `java.time` API level restrictions thanks to ThreeTenBP).

---

## 📦 Installation

OpenStud Driver is distributed via **JitPack** and can be added to Maven or Gradle projects.

### Gradle

1. Add JitPack to your root `build.gradle`:
```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add the dependency to your module's `build.gradle`:
```groovy
dependencies {
    implementation 'com.github.matypist:openstud_driver:0.61.4'
}
```

### Maven

1. Add the JitPack repository to your `pom.xml`:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

2. Add the dependency:
```xml
<dependency>
    <groupId>com.github.matypist</groupId>
    <artifactId>openstud_driver</artifactId>
    <version>0.61.4</version>
</dependency>
```

---

## 🚀 Features

| Area | Supported Operations |
|---|---|
| **Authentication** | Login, automatic token refresh, security question retrieval, password recovery, and password reset |
| **Student Profile** | Personal & academic info, alias/email fields, PDF certificates, student photo, and student card |
| **Exams & Reservations** | Completed and doable exams, active and available reservations, booking & cancellation, PDF receipts, calendar events, and OPIS course surveys |
| **Taxes & ISEE** | Paid and unpaid tuition slips, payment slip PDFs, current ISEE, and ISEE history |
| **Classrooms** | Classroom search and daily timetables |
| **Campus Info** | Sapienza news and university newsletter events |

---

## 💻 Quick Start

```java
import matypist.openstud.driver.core.Openstud;
import matypist.openstud.driver.core.OpenstudBuilder;
import matypist.openstud.driver.core.models.ExamDoable;
import matypist.openstud.driver.core.models.ExamDone;
import matypist.openstud.driver.core.models.ExamReservation;
import matypist.openstud.driver.core.models.Student;
import matypist.openstud.driver.core.models.Tax;
import org.apache.commons.lang3.tuple.Pair;

import java.util.List;
import java.util.logging.Logger;

Logger logger = Logger.getLogger("matypist.openstud");

// Create an Openstud instance and authenticate
Openstud os = new OpenstudBuilder()
        .setStudentID("1234567")
        .setPassword("myPassword")
        .setLogger(logger)
        .build();
os.login();

// Fetch student profile info
Student student = os.getInfoStudent();

// Fetch completed and doable exams
List<ExamDone> completed = os.getExamsDone();
List<ExamDoable> doable = os.getExamsDoable();

// Check active reservations and search available exam sessions
List<ExamReservation> active = os.getActiveReservations();
List<ExamReservation> available = os.getAvailableReservations(doable.get(0), student);

// Book an exam session
Pair<Integer, String> bookingResult = os.insertReservation(available.get(0));

// Download the PDF receipt for an active reservation
byte[] receiptPdf = os.getExamReservationPDF(active.get(0));

// Cancel an active reservation
int deleteResult = os.deleteReservation(active.get(0));

// Retrieve paid and unpaid tuition slips
List<Tax> paidTaxes = os.getPaidTaxes();
List<Tax> unpaidTaxes = os.getUnpaidTaxes();
```

---

## 🛠️ Building from Source

### Prerequisites
- **JDK 8+**
- **Apache Maven**

### Build & Test
```bash
git clone https://github.com/matypist/openstud_driver.git
cd openstud_driver

# Build the JAR without running live integration tests
mvn package -DskipTests
```

The compiled JAR is generated in the `target/` directory. To install it into your local Maven repository, run `mvn install -DskipTests`.

---

## 📚 Dependencies

- [OkHttp](https://github.com/square/okhttp)
- [Apache HttpComponents](https://hc.apache.org/)
- [org.json](https://github.com/stleary/JSON-java)
- [jsoup](https://jsoup.org/)
- [ThreeTenBP](https://github.com/ThreeTen/threetenbp)
- [Apache Commons Lang](https://commons.apache.org/proper/commons-lang/), [Commons IO](https://commons.apache.org/proper/commons-io/), and [Commons Validator](https://commons.apache.org/proper/commons-validator/)
- [Kapitalize](https://github.com/LithiumSR/Kapitalize)
- [JUnit 4](https://junit.org/junit4/) *(test scope)*

---

## ✨ Credits

Originally developed by [Leonardo Sarra](https://github.com/leosarra/) with major contributions by **Luigi Russo**, and currently maintained in this fork by [Matteo Collica](https://github.com/matypist/) for [**OpenStud+**](https://github.com/matypist/openstud_client).

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see [LICENSE](LICENSE) for details.
