import 'package:flutter/material.dart';

void main() {
  runApp(const TaxiStrilaApp());
}

class TaxiStrilaApp extends StatelessWidget {
  const TaxiStrilaApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Таксі Стріла — Козятин',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        primaryColor: const Color(0xFFFFD600),
        scaffoldBackgroundColor: const Color(0xFF121212),
        colorScheme: const ColorScheme.dark(
          primary: Color(0xFFFFD600),
          secondary: Color(0xFFFFD600),
        ),
        useMaterial3: true,
      ),
      home: const RoleSelectorScreen(),
    );
  }
}

// Модель замовлення
class TaxiOrder {
  final String id;
  final String from;
  final String to;
  final int price;
  bool isCompleted;

  TaxiOrder({
    required this.id,
    required this.from,
    required this.to,
    required this.price,
    this.isCompleted = false,
  });
}

// Спільний стан додатка (імітація бази даних Firebase)
class AppState extends ChangeNotifier {
  double driverBalance = 10.0; // Стартовий баланс водія
  double adminTotalEarned = 0.0; // Зароблено адміністратором
  final double commissionPerOrder = 2.0; // Комісія 2 грн
  final double minTopUpAmount = 700.0; // Мінімальне поповнення 700 грн

  List<TaxiOrder> orders = [
    TaxiOrder(id: '101', from: 'Залізничний вокзал (Козятин)', to: 'Центр, вул. Героїв Майдану', price: 85),
    TaxiOrder(id: '102', from: 'Міська лікарня (ПРБ)', to: 'вул. Винниченка, 42', price: 95),
    TaxiOrder(id: '103', from: 'Ринок Хлібодар', to: 'с. Махаринці (центр)', price: 140),
  ];

  List<String> transactions = [
    'Бонус при реєстрації: +10.00 грн',
  ];

  // Поповнення балансу водієм (мінімум 700 грн)
  bool topUpBalance(double amount) {
    if (amount < minTopUpAmount) return false;
    driverBalance += amount;
    transactions.insert(0, 'Поповнення на карту: +${amount.toStringAsFixed(2)} грн');
    notifyListeners();
    return true;
  }

  // Завершення замовлення та списання 2 грн
  bool completeOrder(TaxiOrder order) {
    if (driverBalance < commissionPerOrder) return false;
    driverBalance -= commissionPerOrder;
    adminTotalEarned += commissionPerOrder;
    order.isCompleted = true;
    transactions.insert(0, 'Комісія за замовлення #${order.id}: -2.00 грн');
    notifyListeners();
    return true;
  }

  // Ручне нарахування адміністратором
  void adminAddFunds(double amount) {
    driverBalance += amount;
    transactions.insert(0, 'Адміністратор нарахував: +${amount.toStringAsFixed(2)} грн');
    notifyListeners();
  }
}

final appState = AppState();

// Екран вибору ролі (для демонстрації Водія та Адміна)
class RoleSelectorScreen extends StatelessWidget {
  const RoleSelectorScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('ТАКСІ СТРІЛА • КОЗЯТИН', style: TextStyle(fontWeight: FontWeight.bold)),
        centerTitle: true,
      ),
      body: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            const Icon(Icons.local_taxi, size: 80, color: Color(0xFFFFD600)),
            const SizedBox(height: 16),
            const Text(
              'Служба таксі м. Козятин\nВінницька область',
              textAlign: TextAlign.center,
              style: TextStyle(fontSize: 18, color: Colors.white70),
            ),
            const SizedBox(height: 40),
            ElevatedButton.icon(
              style: ElevatedButton.styleFrom(
                backgroundColor: const Color(0xFFFFD600),
                foregroundColor: Colors.black,
                padding: const EdgeInsets.symmetric(vertical: 16),
              ),
              icon: const Icon(Icons.drive_eta),
              label: const Text('УВІЙТИ ЯК ВОДІЙ', style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
              onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => const DriverScreen())),
            ),
            const SizedBox(height: 16),
            OutlinedButton.icon(
              style: OutlinedButton.styleFrom(
                foregroundColor: const Color(0xFFFFD600),
                side: const BorderSide(color: Color(0xFFFFD600)),
                padding: const EdgeInsets.symmetric(vertical: 16),
              ),
              icon: const Icon(Icons.admin_panel_settings),
              label: const Text('ПАНЕЛЬ АДМІНІСТРАТОРА', style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
              onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => const AdminScreen())),
            ),
          ],
        ),
      ),
    );
  }
}

// ЕКРАН ВОДІЯ
class DriverScreen extends StatefulWidget {
  const DriverScreen({super.key});

  @override
  State<DriverScreen> createState() => _DriverScreenState();
}

class _DriverScreenState extends State<DriverScreen> {
  final TextEditingController _amountController = TextEditingController(text: '700');

  void _showTopUpDialog() {
    showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Поповнення балансу'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text('Мінімальний платіж на карту: 700 грн.', style: TextStyle(color: Colors.amber)),
            const SizedBox(height: 12),
            TextField(
              controller: _amountController,
              keyboardType: TextInputType.number,
              decoration: const InputDecoration(
                labelText: 'Сума (грн)',
                border: OutlineInputBorder(),
              ),
            ),
          ],
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx), child: const Text('Скасувати')),
          ElevatedButton(
            style: ElevatedButton.styleFrom(backgroundColor: const Color(0xFFFFD600), foregroundColor: Colors.black),
            onPressed: () {
              final val = double.tryParse(_amountController.text) ?? 0;
              if (val < 700) {
                ScaffoldMessenger.of(context).showSnackBar(
                  const SnackBar(content: Text('Помилка: Мінімальна сума поповнення — 700 грн!'), backgroundColor: Colors.red),
                );
                return;
              }
              setState(() {
                appState.topUpBalance(val);
              });
              Navigator.pop(ctx);
              ScaffoldMessenger.of(context).showSnackBar(
                SnackBar(content: Text('Баланс поповнено на $val грн!'), backgroundColor: Colors.green),
              );
            },
            child: const Text('Оплатити на карту'),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Кабінет водія • Стріла')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            // Картка балансу
            Card(
              color: const Color(0xFF1E1E1E),
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text('Ваш баланс:', style: TextStyle(color: Colors.white70)),
                        Text(
                          '${appState.driverBalance.toStringAsFixed(2)} грн',
                          style: TextStyle(
                            fontSize: 26,
                            fontWeight: FontWeight.bold,
                            color: appState.driverBalance >= 2 ? Colors.greenAccent : Colors.redAccent,
                          ),
                        ),
                        const Text('Комісія: 2.00 грн / замовлення', style: TextStyle(fontSize: 12, color: Colors.white54)),
                      ],
                    ),
                    ElevatedButton(
                      style: ElevatedButton.styleFrom(backgroundColor: const Color(0xFFFFD600), foregroundColor: Colors.black),
                      onPressed: _showTopUpDialog,
                      child: const Text('Поповнити\n(від 700 грн)', textAlign: TextAlign.center),
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 16),
            const Text('Доступні замовлення (Козятин):', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
            const SizedBox(height: 8),
            Expanded(
              child: ListView.builder(
                itemCount: appState.orders.length,
                itemBuilder: (context, index) {
                  final order = appState.orders[index];
                  return Card(
                    margin: const EdgeInsets.only(bottom: 10),
                    child: ListTile(
                      title: Text('${order.from} → ${order.to}', style: const TextStyle(fontWeight: FontWeight.bold)),
                      subtitle: Text('Тариф клієнту: ${order.price} грн • Списання з вас: 2 грн'),
                      trailing: order.isCompleted
                          ? const Text('Виконано', style: TextStyle(color: Colors.green))
                          : ElevatedButton(
                              style: ElevatedButton.styleFrom(backgroundColor: const Color(0xFFFFD600), foregroundColor: Colors.black),
                              onPressed: () {
