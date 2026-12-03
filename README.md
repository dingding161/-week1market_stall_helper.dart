# -week1market_stall_helper.dart

import 'dart:io';

// Stall information
const String stallName = 'Kalobeyei Fresh Fish Stall';
const String productName = 'Tilapia';
const double pricePerKg = 300;

// Function 1: Calculate the price after discount
double applyDiscount(int kilograms) {
  int freeKg = kilograms ~/ 10;
  double discount = freeKg * pricePerKg;

  double totalPrice = (kilograms * pricePerKg) - discount;

  return totalPrice;
}

// Function 2: Give advice to customers
String marketAdvice(int kilograms) {
  if (kilograms <= 0) {
    return 'Please enter a valid quantity.';
  } else if (kilograms >= 10) {
    return 'Great deal! You qualify for a discount.';
  } else if (kilograms >= 5) {
    return 'Good choice! Buy 10 kg to get a discount.';
  } else {
    return 'Thank you for shopping with us!';
  }
}

// Function 3: Calculate total savings using a while loop
double calculateSavings(int kilograms) {
  int kg = 1;
  double savings = 0;

  while (kg <= kilograms) {
    if (kg % 10 == 0) {
      savings += pricePerKg;
    }

    kg++;
  }

  return savings;
}

// Function 4: Display a price list using a for loop
void showPriceList() {
  print('\n--- FISH PRICE LIST ---');

  for (int kg = 1; kg <= 15; kg++) {
    double price = applyDiscount(kg);

    print('$kg kg = KSh ${price.toStringAsFixed(0)}');
  }
}

// Function 5: Display a customer quotation
void showQuote(int kilograms) {
  double normalPrice = kilograms * pricePerKg;
  double savings = calculateSavings(kilograms);
  double finalPrice = applyDiscount(kilograms);

  print('\n--- CUSTOMER QUOTATION ---');
  print('Product: $productName');
  print('Quantity: $kilograms kg');
  print('Normal price: KSh ${normalPrice.toStringAsFixed(0)}');
  print('Discount: KSh ${savings.toStringAsFixed(0)}');
  print('Final price: KSh ${finalPrice.toStringAsFixed(0)}');
  print('Savings: KSh ${savings.toStringAsFixed(0)}');
  print('Advice: ${marketAdvice(kilograms)}');
}

// Main function
void main() {
  print('================================');
  print('WELCOME TO $stallName');
  print('================================');

  print('Product: $productName');
  print('Price per kg: KSh ${pricePerKg.toStringAsFixed(0)}');

  // Display the price list
  showPriceList();

  // Answer common customer questions
  print('\n--- COMMON CUSTOMER QUESTIONS ---');

  print('\nPrice for 7 kg:');
  showQuote(7);

  print('\nPrice for 10 kg:');
  showQuote(10);

  // Ask the customer for their own quantity
  print('\n--- CUSTOMER CALCULATOR ---');
  stdout.write('Enter kilograms you want to buy: ');

  String? input = stdin.readLineSync();
  int? kilograms = int.tryParse(input ?? '');

  if (kilograms == null || kilograms <= 0) {
    print('Invalid quantity. Please enter a positive whole number.');
  } else {
    showQuote(kilograms);
  }

  print('\nThank you for visiting $stallName!');
}
