//本题需要注意的有两点：
//一是str1要足够大
//二是要保存str1的首地址
char* my_strcpy(char* str1, const char* str2)
{
	assert(str1 && str2);//最好加上断言
	char* ret = str1;//注意哦，记得保存str1的首地址
	while (*str1++ = *str2++)
	{
		;
	}
	return ret;
}
【敲黑板】：本题需要注意的有两点：

str1要足够大
保存str1的首地址 