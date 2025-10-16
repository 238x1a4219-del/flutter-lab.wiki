import 'package:flutter/material.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';

class OrderForm extends StatefulWidget {
  @override
  _OrderFormState createState() => _OrderFormState();
}

class _OrderFormState extends State<OrderForm> {
  final TextEditingController _cakeTypeController = TextEditingController();
  final TextEditingController _instructionsController = TextEditingController();
  String _size = 'Medium';
  int _quantity = 1;

  final FirebaseAuth _auth = FirebaseAuth.instance;
  final CollectionReference orders = FirebaseFirestore.instance.collection('orders');

  void _placeOrder() async {
    final user = _auth.currentUser;
    if (user == null) return;

    await orders.add({
      'userId': user.uid,
      'cakeType': _cakeTypeController.text,
      'size': _size,
      'quantity': _quantity,
      'instructions': _instructionsController.text,
      'status': 'Pending',
      'timestamp': FieldValue.serverTimestamp(),
    });

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text("Order placed successfully!")),
    );

    _cakeTypeController.clear();
    _instructionsController.clear();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Place Cake Order")),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            TextField(
              controller: _cakeTypeController,
              decoration: InputDecoration(labelText: "Cake Type"),
            ),
            DropdownButton<String>(
              value: _size,
              onChanged: (value) => setState(() => _size =_
