# My-first-project
Проект для дисциплины введение в проф деятельность

Описание
Разработать консольное приложение для симуляции процесса продажи и бронирования билетов (на самолет или в кинотеатр). Программа должна управлять базой данных рейсов/сеансов, визуализировать схему зала (салона), регистрировать пассажиров и исключать возможность повторной покупки одного и того же места.
Язык разработки: С++
Интерфейс: консольный(CLI)
Парадигма: объектно-ориентированное программирование(ООП)
Структура данных 
Программа строится на взаимодействии четырех ключевых классов:
1. Seat (Место):
	 Поля: int row (ряд), int number (номер), bool isOccupied (занято/свободно), double price (стоимость билета).
     Методы: Конструктор, book() (занять), release() (освободить), getStatus() (вернуть true, если занято).
2. Passenger (Пассажир / Покупатель):
	 Поля: std::string firstName (имя), std::string lastName (фамилия), std::string documentId (номер паспорта или ID).
3. Flight (Рейс / Сеанс):
	 Поля: std::string flightNumber (номер рейса, например, "SU-100"), std::string destination (город назначения), std::vector<std::vector<Seat>> seatingChart (двумерная сетка кресел).
	 Методы: displayMap() — отрисовка зала в консоли, reserveSeat(row, col) — валидация и бронирование.
4. Ticket (Билет):
	 Поля: Уникальный int ticketId, объект Passenger, номер рейса, номер конкретного места.
	 Методы: printTicket() — красивый вывод чека/билета в консоль.
Функционал приложения 
При запуске программа автоматически генерирует 2–3 тестовых рейса со свободными залами (например, 5 рядов по 6 кресел в каждом) и открывает Главное меню:
1. Просмотр доступных рейсов: Вывод списка (Номер рейса  Куда летит  Сколько свободных мест).
2. Показ карты мест: Пользователь выбирает рейс, программа выводит сетку. Свободные места обозначаются как [ . ], занятые — как [ X ]. Ряды и столбцы обязательно пронумерованы для удобства.
3. Бронирование билета:
	 Пользователь вводит номер рейса.
     Вводит ряд и место (например: ряд 2, место 4).
	 Проверка: Если место уже занято или координат не существует, программа выдает предупреждение и возвращает в меню.
	 Если место свободно, запрашиваются данные пассажира (Имя, Фамилия, Паспорт).
     Место переводится в статус isOccupied = true. Создается билет и выводится на экран сообщение: «Успешно! Ваш билет №1234 оформлен».
4. Список купленных билетов: Просмотр всех оформленных в текущей сессии билетов.
5. Выход.
Польза этого проекта
1. Чистый код и ООП: Разделение логики по разным файлам(.h и .cpp).
   Понимание инкапсуляции(private/public)
2. Сложные структуры данных: Управление вложенными контейнерами(std::vector внутри std::vector)
3. Защита от дурака(Валидация): Обработка некорректного ввода пользователя(если вместо цифры ряда ввели букву,  или если указали несуществующее место).
cpp(код)
#include <iostream>
#include <vector>
#include <string>

class Seat {
private:
    int row;
    int number;
    bool isOccupied;
    double price;

public:
    Seat(int r = 0, int num = 0, double p = 0.0)
        : row(r), number(num), isOccupied(false), price(p) {}

    bool getStatus() const { return isOccupied; }
    double getPrice() const { return price; }
    void book() { isOccupied = true; }
};

class Passenger {
public:
    std::string firstName;
    std::string lastName;
    std::string passport;
};

class Ticket {
private:
    int ticketId;
    std::string flightNumber;
    int row;
    int seatNumber;
    Passenger passenger;
    double price;

public:
    Ticket(int id, std::string flight, int r, int sNum, Passenger p, double pr)
        : ticketId(id), flightNumber(flight), row(r), seatNumber(sNum), passenger(p), price(pr) {}

    void printTicket() const {
        std::cout << "\n--- БИЛЕТ № " << ticketId << " ---\n"
                  << "Рейс: " << flightNumber << "\n"
                  << "Пассажир: " << passenger.lastName << " " << passenger.firstName << "\n"
                  << "Паспорт: " << passenger.passport << "\n"
                  << "Место: Ряд " << row << ", Кресло " << seatNumber << "\n"
                  << "Цена: " << price << " руб.\n";
    }
};

class Flight {
private:
    std::string flightNumber;
    std::string destination;
    int rowsCount;
    int seatsPerRow;
    std::vector<std::vector<Seat>> seatingChart;

public:
    Flight(std::string num, std::string dest, int r, int s)
        : flightNumber(num), destination(dest), rowsCount(r), seatsPerRow(s) {
        seatingChart.resize(rowsCount);
        for (int i = 0; i < rowsCount; ++i) {
            double currentPrice = (i < 2) ? 5000.0 : 2500.0;
            for (int j = 0; j < seatsPerRow; ++j) {
                seatingChart[i].push_back(Seat(i + 1, j + 1, currentPrice));
            }
        }
    }

    std::string getFlightNumber() const { return flightNumber; }
    std::string getDestination() const { return destination; }

    void displayMap() const {
        std::cout << "\nСхема рейса " << flightNumber << " (" << destination << "):\n  ";
        for (int j = 1; j <= seatsPerRow; ++j) {
            std::cout << " " << j << " ";
        }
        std::cout << "\n";

        for (int i = 0; i < rowsCount; ++i) {
            std::cout << (i + 1) << " ";
            for (int j = 0; j < seatsPerRow; ++j) {
                std::cout << (seatingChart[i][j].getStatus() ? "[X]" : "[.]");
            }
            std::cout << "\n";
        }
    }

    bool bookSeat(int r, int sNum, Passenger p, int ticketId, std::vector<Ticket>& ticketBase) {
        if (r < 1 || r > rowsCount || sNum < 1 || sNum > seatsPerRow) {
            std::cout << "Такого места не существует!\n";
            return false;
        }

        if (seatingChart[r - 1][sNum - 1].getStatus()) {
            std::cout << "Место уже забронировано!\n";
            return false;
        }

        seatingChart[r - 1][sNum - 1].book();
        Ticket newTicket(ticketId, flightNumber, r, sNum, p, seatingChart[r - 1][sNum - 1].getPrice());
        ticketBase.push_back(newTicket);

        std::cout << "Успешно забронировано!\n";
        newTicket.printTicket();
        return true;
    }
};

int main() {
    setlocale(LC_ALL, "Russian");

    std::vector<Flight> flights = {
        Flight("SU-100", "Москва", 5, 6),
        Flight("SU-250", "Сочи", 4, 4)
    };

    std::vector<Ticket> globalTickets;
    int nextTicketId = 1001;
    int choice = 0;

    while (choice != 5) {
        std::cout << "\n1. Список рейсов\n"
                  << "2. Карта мест\n"
                  << "3. Забронировать билет\n"
                  << "4. Купленные билеты\n"
                  << "5. Выход\n"
                  << "Выбор: ";
        std::cin >> choice;

        if (choice == 1) {
            for (const auto& flight : flights) {
                std::cout << flight.getFlightNumber() << " - " << flight.getDestination() << "\n";
            }
        }
        else if (choice == 2) {
            std::string fNum;
            std::cout << "Номер рейса: ";
            std::cin >> fNum;

            for (const auto& flight : flights) {
                if (flight.getFlightNumber() == fNum) {
                    flight.displayMap();
                }
            }
        }
        else if (choice == 3) {
            std::string fNum;
            std::cout << "Номер рейса: ";
            std::cin >> fNum;

            for (auto& flight : flights) {
                if (flight.getFlightNumber() == fNum) {
                    flight.displayMap();

                    int r, s;
                    std::cout << "Ряд и место: ";
                    std::cin >> r >> s;

                    Passenger p;
                    std::cout << "Имя, фамилия и паспорт: ";
                    std::cin >> p.firstName >> p.lastName >> p.passport;

                    if (flight.bookSeat(r, s, p, nextTicketId, globalTickets)) {
                        nextTicketId++;
                    }
                }
            }
        }
        else if (choice == 4) {
            for (const auto& ticket : globalTickets) {
                ticket.printTicket();
            }
        }
    }

    return 0;
}
