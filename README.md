# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [V] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [V] Commit: `Create Notification model struct.`
    -   [V] Commit: `Create SubscriberRequest model struct.`
    -   [V] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [V] Commit: `Implement add function in Notification repository.`
    -   [V] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [V] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [V] Commit: `Create Notification service struct skeleton.`
    -   [V] Commit: `Implement subscribe function in Notification service.`
    -   [V] Commit: `Implement subscribe function in Notification controller.`
    -   [V] Commit: `Implement unsubscribe function in Notification service.`
    -   [V] Commit: `Implement unsubscribe function in Notification controller.`
    -   [V] Commit: `Implement receive_notification function in Notification service.`
    -   [V] Commit: `Implement receive function in Notification controller.`
    -   [V] Commit: `Implement list_messages function in Notification service.`
    -   [V] Commit: `Implement list function in Notification controller.`
    -   [V] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1
1. Penggunaan RwLock<> dibutuhkan karena aplikasi web dibuat dengan sifat multi-threaded dan variabel NOTIFICATIONS sebagai variabel statis yang dapat diakses oleh semua request dari thread harus dijaga dengan mekanisme sinkronisasi sehingga tidak akan terjadi race condition ketika ada akses data yang bersamaan. Lalu, implementasi sinkronisasi menggunakan RwLock dan bukan Mutex adalah karena jika menggunakan Mutex, maka thread akan antre untuk membaca ataupun menulis suatu data yang diakses bersamaan. Hal tersebut karena Mutex akan mengunci total data tersebut setiap ada thread yang melakukan operasi manipulasi data. Akan tetapi, pada RwLock, setiap thread dapat membaca data bersamaan tanpa saling blokir, hanya saja data shared memory akan dikunci jika ada salah satu thread yang ingin menulis ke dalamnya.

2. Rust membutuhkan lazy_static untuk mendefinisikan Vec dan DashMap sebagai variabel statis karena Rust mewajibkan semua variabel static untuk diinitialize menggunakan nilai konstan yang sudah pasti dan teridentifikasi pada proses compiling. Selain itu, struktur data Vec dan DashMap membutuhkan alokasi memori dinamis di Heap yang prosesnya berjalan ketika runtime. Oleh sebab itu, lazy_static digunakan untuk memecahkan masalah dengan menunda proses initialize alokasi memori tersebut sampai variabel statisnya dipanggil untuk pertama kalinya saat runtime. Hal ini berbeda dengan Java yang memiliki JVM untuk menangani inisiaslisasi statis secara otomatis karena Rust mengutamakan memory safety dan menganggap bahwa mutasi pada variabel static berisiko untuk terjadinya race condition.

#### Reflection Subscriber-2
1. Melalui src/lib.rs, saya menemukan bahwa aplikasi ini memiliki konfigurasi aplikasi yang fleksibel. Hal tersebut tertunjuk pada adanya penggunaan dotenv dan rocket::figment untuk membaca pengaturan aplikasi sehingga pengembang dapat melakukan inisiasi aplikasi yang sama dengan port berbeda karena port secara mudah diubah melalui .env file. Hal yang unik pada penerapan konfigurasi ini juga menggunakan semacam interface-implementation sehingga ada nilai defaultnya. Lalu, saya juga mempelajari bahwa aplikasi mendeklarasikan reqwest::client secara global secara static sehingga aplikasi cukup menggunakan ulang koneksi yang sudah dibuat ketika aplikasi pertama kali berjalan. Satu hal lagi yang saya pelajari adalah adanya standardisasi error handling sehingga program yang ingin handle error cukup memanggil compose_error_response() dan melengkapi parameternya. Hal tersebut sangat baik untuk menjaga konsistensi program.

2. Observer pattern memudahkan dalam plug in subscriber baru karena publisher tidak peduli dengan kondisi Receiver. Publisher hanya menyimpan kontrak berupa URL dari subscriber sehingga kita bisa melakukan spawning banyak receiver baru dan sistem publisher otomatis mengirimkan notifikasi ke semua subscriber terkait tanpa harus mengubah kode lagi. Lalu, ketika saya spawn banyak Receiver dengan port yang berbeda-beda dan satu publisher ternyata ini sangat mudah dilakukan karena setiap instance Receiver berjalan mandiri pada port yang sudah disesuaikan. Hal tersebut diikuti dengan cara kerja Publisher yang dinamis karena ia hanya perlu menerima pendaftaran URL baru ke dalam penyimpanannya dan dapat langsung mengirimkan request HTTP terhadap notfikasi ke semua alamat secara multi-threaded.

3. Saya menggunakan Collection ini baru sampai pengumpulan http requests yang digunakan untuk testing manual atas keberhasilan pengiriman request http dari sisi client. Namun, selanjutnya, saya ingin mencoba jika saya dapat membuat script sederhana untuk proses validasi suatu http response.