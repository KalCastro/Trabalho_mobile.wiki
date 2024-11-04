import 'package:flutter/material.dart';

void main() {
  runApp(TetrisApp());
}

class TetrisApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: TetrisHomePage(),
    );
  }
}

class TetrisHomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color(0xFF4D4D4D),
      body: Center(
        child: Container(
          width: 300,
          height: 600,
          decoration: BoxDecoration(
            color: Color(0xFFA3A377),
            borderRadius: BorderRadius.circular(20),
          ),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                'Tetris',
                style: TextStyle(
                  fontFamily: 'PressStart2P', // Requer fonte retro
                  fontSize: 24,
                  color: Colors.black,
                ),
              ),
              SizedBox(height: 30),
              MenuButton(title: 'Biografia'),
              SizedBox(height: 20),
              MenuButton(title: 'Gameboy'),
              SizedBox(height: 20),
              MenuButton(title: 'Outros Jogos'),
              SizedBox(height: 40),
              TetrisBlocks(),
            ],
          ),
        ),
      ),
    );
  }
}

class MenuButton extends StatelessWidget {
  final String title;

  const MenuButton({required this.title});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: EdgeInsets.symmetric(horizontal: 20, vertical: 10),
      decoration: BoxDecoration(
        color: Color(0xFF4D4D4D),
        borderRadius: BorderRadius.circular(10),
      ),
      child: Text(
        title,
        style: TextStyle(
          fontFamily: 'PressStart2P', // Requer fonte retro
          fontSize: 14,
          color: Colors.white,
        ),
      ),
    );
  }
}

class TetrisBlocks extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: Padding(
        padding: const EdgeInsets.all(20.0),
        child: GridView.builder(
          physics: NeverScrollableScrollPhysics(),
          gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
            crossAxisCount: 10,
          ),
          itemBuilder: (context, index) {
            if (index % 3 == 0) {
              return Container(
                margin: EdgeInsets.all(1),
                color: Color(0xFF4D4D4D),
              );
            } else {
              return Container(
                margin: EdgeInsets.all(1),
                color: Color(0xFFA3A377),
              );
            }
          },
          itemCount: 100,
        ),
      ),
    );
  }
}