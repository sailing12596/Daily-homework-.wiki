#include<stdio.h>
#include<stdlib.h>
#include<final_input.c>//输入模块 
#include<data_process.c>//处理数据模块 
#include<genetic.c> //GA算法模块 

#define population_size 100//种群大小
#define Pm 0.005//变异率 
#define Pc 0.90 //交叉率 

struct ITEM {
	int mach[20] ;
	int num = 0;
	float time[20];
	
};

int main(void)
{
	int num_mach,num_item; 
	scanf("%d %d", &num_item, &num_mach);
	struct ITEM item[num_item ];//创建工件结构体数组 
	input(item,num_item);
	int popu[population_size][length_chro];//创建染色体数组
	init_popu(popu,item);
}