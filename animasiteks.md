
#include<iostream>
#include<conio.h>
#include<stdio.h>
#include<windows.h>
#include<stdlib.h>
#include<string.h>
using namespace std;
//prosedur animasi delay
void delay(void){
	int delay;
	delay = 1;
	while(delay<100000000){
		delay++;
	}
}

//gotoxy
void gotoxy(int x, int y){
	COORD coord;
	coord.X = x;
	coord.Y = y;
	SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE),coord);
}
//prosedur huruf c
void c(){
	int j, i;
	system("color 01");
	for(i=24; i>=12; i--){
		gotoxy(i,5);
		cout<<"*";
		delay();
	}
		for(i=6; i<=15; i++){
		gotoxy(11,i);
		cout<<"*";
		delay();
	}
		for(i=12; i<=24; i++){
		gotoxy(i,16);
		cout<<"*";
		delay();
	}
}
//prosedur +
void p(){
	int j, i;
	system("color 02");
	for(i=45; i>=30; i--){
		gotoxy(i,11);
		cout<<"*";
		delay();
	}
		for(i=6; i<=15; i++){
		gotoxy(37,i);
		cout<<"*";
		delay();
	}
		
}
void pp(){
	int j, i;
	system("color 03");
	for(i=70; i>=55; i--){
		gotoxy(i,11);
		cout<<"*";
		delay();
	}
		for(i=6; i<=16; i++){
		gotoxy(63,i);
		cout<<"*";
		delay();
	}
		
}


void garis(){
	int j, i;
	system("color 07");
	for(i=3; i<=58; i++){
		gotoxy(i,2);
		cout<<"*";
		delay();
	}
		
}


int main(){
	c();
	p();
	pp();
	garis();
	
	getch();
	return 0;
}
