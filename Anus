int main(void)
{
    printf("+------------------------------------------+\n");
    printf("| %-40s |\n", "GEEKS CAFE - Receipt #0427");
    printf("+------------------------------------------+\n");
    printf("| %-20s %3s %7s %7s |\n", "Item", "Qty", "Price", "Amount");
    printf("| %-20s %3d %7.2f %7.2f |\n", "Chicken Karahi", 2, 1450.00, 2 * 1450.00);
    printf("| %-20s %3d %7.2f %7.2f |\n", "Garlic Naan", 6, 90.00, 6 * 90.00);
 printf("| %-20s %3d %7.2f %7.2f |\n", "Mint Margarita", 3, 375.50, 3 * 375.50);
    printf("| %-20s %3d %7.2f %7.2f |\n", "Kheer", 4, 260.25, 4 * 260.25);
    printf("+------------------------------------------+\n");
    printf("| %-32s %7.2f |\n", "Subtotal", (2 * 1450.00 + 6 * 90.00 + 3 * 375.50 + 4 * 260.25);
    printf("| %-32s %7.2f |\n", "GST 16%%",(2 * 1450.00 + 6 * 90.00 + 3 * 375.50 + 4 * 260.25) * 0.16);
    printf("| %-32s %7.2f |\n", "TOTAL",(2 * 1450.00 + 6 * 90.00 + 3 * 375.50 + 4 * 260.25) * 1.16);
    printf("+------------------------------------------+\n");
    printf("| %-40s |\n", "Paid by card - Thank you!");
    printf("+------------------------------------------+\n");
    return 0;
}

printf("#include <stdio.h>\nint main(void)\n{\nprintf(\"hello, \\\"world\\\"\\n\");\nreturn 0;\n}\n");
    return 0;
}

int printf(const char *, ...);
int main(void)
{
printf("hello, world\n");
return 0;
}

/* Receipt printer (version 2) */
int main(void)
{
    printf("Item:\tPen\n");
    printf("Qty:\t%d\n", 3);
    printf("Price:\t%.2f\n", 25.5);
    printf("Total:\t%f\n", 3 * 25.5);
    printf("Note:\tPrices include 5%% tax\n");
    printf(Thank you\n \
           for shopping!\n);
    printf("%s bought %d pens\n", "Ali", 3);
    return 0;
}

int main(void) {
  long long s;
    
    scanf("%lld", &s);
    long long yr   = s / 31536000;
    long long days    = (s % 31536000) / 86400;
    long long hrs   = (s % 86400) / 3600;
    long long min = (s % 3600) / 60;
    long long se = s % 60;

    printf("%lld s = %lld years, %lld days,  %02lld:%02lld: \%02lld: \n", s, yr, days, hrs, min, se);


long long amount;
    scanf("%lld", &amount);

    long long n5000 = amount / 5000;
    long long n1000 = (amount % 5000) / 1000;
    long long n500  = (amount % 1000) / 500;
    long long n100  = (amount % 500) / 100;
    long long n50   = (amount % 100) / 50;
    long long n20   = (amount % 50) / 20;
    long long n10   = ((amount % 50) % 20) / 10;
    long long coins = amount % 10;
 printf("5000: %lld\n1000: %lld\n500:  %lld\n100:  %lld\n50:   %lld\n20:   \
%lld\n10:   %lld\nCoins: %lld\n",n5000, n1000, n500, n100, n50, n20, n10, coins); 
   return 0;
}

int main(void) {
    int dig;
   printf("Enter a 5 digit number: ");
    scanf("%d",&dig);
    int n1 = dig % 10;
    int n2 = (dig/10) % 10;
    int n3 = (dig/100) % 10;
    int n4 = (dig/1000) % 10;
    int n5 = (dig/10000) % 10;
    printf("Digits: %d %d %d %d %d\n",n5,n4,n3,n2,n1);

    int rever = (n1*10000)+(n2*1000)+(n3*100)+(n4*10)+n5;
    printf("Reverse: %05d\n",rever);

    printf("Sum: %d\n",n1+n2+n3+n4+n5);

    int swap = (n1*10000)+(n4*1000)+(n3*100)+(n2*10)+n5;
    printf("Swapped ends: %05d\n",swap);

     int left = (n4*10000)+(n3*1000)+(n2*100)+(n1*10)+n5;
    printf("shifted left: %05d\n",left);

    int right = (n1 * 10000)+(n5 * 1000)+(n4 * 100)+(n3 * 10)+n2;
    printf("Shifted right: %05d\n",right);

    printf("Difference n-rever: %d\n",dig-rever);

    return 0;
}

#include <stdio.h>

int main() {
    int month, year, i, days, start_day, total_days;
    int leap, pad, len;

    while (1) {
        printf("Enter month (1-12) and year (1583 or later) (enter 0 to exit): ");
        scanf("%d", &month);
        if (month == 0) {
            break;
        }
        scanf("%d", &year);

        if (month < 1 || month > 12 || year < 1583) {
            printf("Invalid input\n");
            return 0;
        }
        if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0)) {
            leap = 1;
        } else {
            leap = 0;
        }
        if (month == 2) {
            if (leap == 1) {
                days = 29;
            } else {
                days = 28;
            }
        } else if (month == 4 || month == 6 || month == 9 || month == 11) {
            days = 30;
        } else {
            days = 31;
        }
        total_days = 0;
        for (i = 1583; i < year; i++) {
            if ((i % 400 == 0) || (i % 4 == 0 && i % 100 != 0)) {
                total_days += 366;
            } else {
                total_days += 365;
            }
     }
        for (i = 1; i < month; i++) {
            if (i == 2) {
                if (leap == 1) {
                    total_days += 29;
                } else {
                    total_days += 28;
                }
            } else if (i == 4 || i == 6 || i == 9 || i == 11) {
                total_days += 30;
            } else {
                total_days += 31;
            }
        }
        start_day = (6 + total_days) % 7;

        int temp = year, year_digits = 0;
        while (temp > 0) {
            year_digits++;
            temp = temp / 10;
        }


        if (month == 5) len = 3;
        else if (month == 6 || month == 7) len = 4;
        else if (month == 3 || month == 4) len = 5;
        else if (month == 8) len = 6;
        else if (month == 1 || month == 10) len = 7;
        else if (month == 9) len = 9;
        else len = 8;

        pad = (20 - (len + 1 + year_digits)) / 2;

        printf("\n");
        for (i = 0; i < pad; i++) {
            printf(" ");
        }

        switch (month) {
            case 1: printf("January"); break;
            case 2: printf("February"); break;
            case 3: printf("March"); break;
            case 4: printf("April"); break;
            case 5: printf("May"); break;
            case 6: printf("June"); break;
            case 7: printf("July"); break;
            case 8: printf("August"); break;
            case 9: printf("September"); break;
            case 10: printf("October"); break;
            case 11: printf("November"); break;
            case 12: printf("December"); break;
        }
        printf(" %d\n", year);
        printf("Su Mo Tu We Th Fr Sa\n");

        for (i = 0; i < start_day; i++) {
            printf("   ");
        }

        for (i = 1; i <= days; i++) {
            printf("%2d ", i);
            if ((start_day + i) % 7 == 0) {
                printf("\n");
            }
        }  if ((start_day + days) % 7 != 0) {
            printf("\n");
        }
        printf("\n");
    }

    return 0;
}

int main() {
    long long n, i, num, steps, peak;
   long long max_steps = 0, max_start = 1,max_peak = 1,                  
   peak_start = 1;
   printf("Upper limit N: ");
    scanf("%lld", &n);

    if (n <= 1) {
        printf("Invalid input\n");
        return 0;
    }

    for (i = 1; i < n; i++) {
        num = i;
        steps = 0;
        peak = i;

        while (num != 1) {
            if (num % 2 == 0) {
                num = num / 2;
            } else {
                num = 3 * num + 1;
            }
            steps++;

            if (num > peak) {
                peak = num;
            }
        }

        if (steps > max_steps) {
            max_steps = steps;
            max_start = i;
        }
        if (peak > max_peak) {
            max_peak = peak;
            peak_start = i;
        }
    }

    printf("Longest chain: start = %lld (steps = %lld)\n", max_start, max_steps);
    printf("Highest peak: start = %lld (peak = %lld)\n", peak_start, max_peak);

    printf("First 12 terms of longest chain:");
    num = max_start;
    for (int j = 0; j < 12; j++) {
        printf(" %lld", num);
        if (num == 1) {
            break;
        }
        if (num % 2 == 0) {
            num = num / 2;
        } else {
            num = 3 * num + 1;
        }
    } printf("\n");

    return 0;
}

int main() {
    int num, i, total = 0, curr, next;
    char roman[50];

    printf("Enter an integer (1-3999): ");
    scanf("%d", &num);

    if (num < 1 || num > 3999) {
        printf("Invalid input\n");
        return 0;
    }

    printf("Roman numeral: ");
    while (num > 0) {
        if (num >= 1000) {
            printf("M");
            num -= 1000;
        } else if (num >= 900) {
            printf("CM");
            num -= 900;
        } else if (num >= 500) {
            printf("D");
            num -= 500;
        } else if (num >= 400) {
            printf("CD");
            num -= 400;
        } else if (num >= 100) {
            printf("C");
            num -= 100;
        } else if (num >= 90) {
            printf("XC");
            num -= 90;
        } else if (num >= 50) {
            printf("L");
            num -= 50;
        } else if (num >= 40) {
            printf("XL");
            num -= 40;
        } else if (num >= 10) {
            printf("X");
            num -= 10;
        } else if (num >= 9) {
            printf("IX");
            num -= 9;
        } else if (num >= 5) {
            printf("V");
            num -= 5;
        } else if (num >= 4) {
            printf("IV");
            num -= 4;
        } else {
            printf("I");
            num -= 1;
        }
    }
    printf("\n");

    printf("Enter a Roman numeral: ");
    scanf("%49s", roman);

    int len = strlen(roman);
    for (i = 0; i < len; i++) {
        switch (roman[i]) {
            case 'I': case 'i': curr = 1; break;
            case 'V': case 'v': curr = 5; break;
            case 'X': case 'x': curr = 10; break;
            case 'L': case 'l': curr = 50; break;
            case 'C': case 'c': curr = 100; break;
            case 'D': case 'd': curr = 500; break;
            case 'M': case 'm': curr = 1000; break;
            default:
                printf("Invalid character\n");
                return 0;
        }

        next = 0;
        if (i + 1 < len) {
            switch (roman[i + 1]) {
                case 'I': case 'i': next = 1; break;
                case 'V': case 'v': next = 5; break;
                case 'X': case 'x': next = 10; break;
                case 'L': case 'l': next = 50; break;
                case 'C': case 'c': next = 100; break;
                case 'D': case 'd': next = 500; break;
                case 'M': case 'm': next = 1000; break;
            }
        }

        if (curr < next) {
            total -= curr;
        } else {
            total += curr;
        }
    }

    printf("Integer value: %d\n", total);
    return 0;
}

#include<stdio.h>

int main() {
    int n, i, j, s, val;
    printf("Enter rows: ");
    scanf("%d", &n);

    if (n <= 0 || n > 13) {
        printf("Wrong input\n");
        return 0;
    }
    for (i = 0; i < n; i++) {
        for (s = 0; s < n - i - 1; s++) {
            printf("  ");
        }
        val = 1;
        for (j = 0; j <= i; j++) {
        printf("%4d", val);
        val = val * (i - j) / (j + 1);
        }
        printf("\n");
    }

    return 0;
}




B)
int main(void) {
    int n = 32;

    for (int row = 0; row < n; row++) {
        for (int space = 0; space < n - 1 - row; space++) {
        printf(" ");
        }

        long long val = 1;
        for (int col = 0; col <= row; col++) {
        if (val % 2 != 0) {
        printf("* ");
        } else {printf("  ");}
        val = val * (row - col) / (col + 1);
        }printf("\n");}
        
    return 0;
}

int main() {
    int epin,npin,pin = 2468,atmp,i = 0,choice,balance = 25000, amo, wamo = 0,limit=20000, tran = 0;

    for (atmp = 1; atmp <= 3; atmp++) {
        printf("Enter PIN: ");
        scanf("%d", &epin);

        if (epin == pin) {
            i = 123456789;
            break;}
        else {printf("Incorrect PIN %d attempts left\n", 3 - atmp);}
    }
    if (i == 0) {
        printf("\tCard blocked\n");
        return 0;
    }

    while (1) {
        printf("\n1. Balance\t2. Deposit\t3. Withdraw\t4. Change PIN\t5. Exit\t");
        printf("\nChoice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Current Balance: Rs %d\n", balance);
                break;

            case 2:
                printf("Enter deposit amount: Rs ");
                scanf("%d", &amo);
                if (amo <= 0) {
                    printf("Invalid amount\n");
               } else if (amo % 100 == 0)
                {
                tran++;
                balance += amo;
                printf("Deposited. New Balance: Rs %d\n",balance);
                } else {
                    printf("Deposit must be a positive multiple of 100.");
                }
                break;

            case 3:
                printf("Withdraw amount: ");
                scanf("%d", &amo);
                if (amo <= 0 || amo % 500 != 0) {
                printf("Invalid amount \n");
                } else if(wamo + amo > limit) {
                printf("Daily limit exceeded. You can withdraw Rs %d more today.",limit-wamo);
                } else {
                    balance -= amo;
                    wamo += amo;
                   int n5000 = amo / 5000;
                   int rem = amo % 5000;
                   int n1000 = rem / 1000;
                   rem = rem % 1000;
                   int n500 = rem / 500;

                printf("Notes: 5000 x %d, 1000 x %d, 500 x %d\n", n5000, n1000, n500);
                printf("Balance: Rs %d\n", balance);
                tran++;
                }
                break;

            case 4:
                printf("New PIN: ");
                scanf("%d", &npin);
                printf("Confirm: ");
                scanf("%d", &epin);
                if (npin < 1000 || npin > 9999) {
                printf("Invalid PIN. Must be 4 digits.\n");
                } else if (npin != epin) {
                printf("PINs do not match.\n");
                } else {
                pin = npin;
                printf("PIN changed.\n");
     
                }
                break;

            case 5:
              printf("%d transaction(s). Goodbye.\n", tran);
                return 0;

            default:
                printf("Invalid choice.\n");
        }
    }
    return 0;
}

int main() {

    int bd, bm, by, td, tm, ty;
    int y, m, d, nextday, nextmonth, nextyear;
    int nextweek, bornweek, born_day, left;
    long long lived, todaynum, nextnum;
    char *weekdays[] = {
        "Monday", "Tuesday", "Wednesday", "Thursday",
        "Friday", "Saturday", "Sunday"};
        
    printf("Birth date (d m y): ");
    scanf("%d %d %d", &bd, &bm, &by);
    printf("Today (d m y): ");
    scanf("%d %d %d", &td, &tm, &ty);
    
    if (!isValidDate(bd, bm, by) || !isValidDate(td, tm, ty)) {
        printf("Invalid date\n");
        return 0;
    }
    todaynum = dayNumber(td, tm, ty);
    
    if (dayNumber(bd, bm, by) > todaynum) {
        printf("Birth date cannot be after today\n");
        return 0;
    }

    bornweek = dayOfWeek(bd, bm, by);
    born_day = dayOfYear(bd, bm, by);
    printf("Born on a %s, day %d of %d\n", \
           weekdays[bornweek], born_day, by);
    lived = todaynum - dayNumber(bd, bm, by);
    printf("Days lived: %lld\n", lived);
    ageYMD(bd, bm, by, td, tm, ty, &y, &m, &d);
    printf("Age: %d years, %d months, %d days\n", y, m, d);

    nextyear = ty;
    nextmonth = bm;
    nextday = bd;

    if (nextmonth == 2 && nextday == 29 && !isLeap(nextyear)) {
        nextday = 28;
    }
    nextnum = dayNumber(nextday, nextmonth, nextyear);

    if (nextnum <= todaynum) {
        nextyear++;
        nextday = bd;
        
    if (nextmonth == 2 && nextday == 29 && !isLeap(nextyear)) {
        nextday = 28;
        }
        nextnum = dayNumber(nextday, nextmonth, nextyear);
    }
    nextweek = dayOfWeek(nextday, nextmonth, nextyear);
    left = nextnum - todaynum;
    printf("Next birthday: %02d/%02d/%d (%s), in %d days\n",
           nextday, nextmonth, nextyear, weekdays[nextweek], left);

    return 0;
}


int isLeap(int year) {

    if (year % 400 == 0) {
        return 1;
    }
    else if (year % 4 == 0 && year % 100 != 0) {
        return 1;
    }else {
        return 0;
    }
}


int daysInMonth(int month, int year) {

    if (month == 2) {
        if (isLeap(year)) {
            return 29;
        }else {
            return 28;
        }
    }else if (month == 4 || month == 6 || month == 9 || month == 11) {
        return 30;
    }else {
        return 31;
    }
}


int isValidDate(int day, int month, int year) {
    
    if (year < 1 || month < 1 || month > 12 || day < 1) {
        return 0;
    }
    if (day > daysInMonth(month, year)) {
        return 0;
    }
    return 1;
}


int dayOfYear(int day, int month, int year) {
    int i, total = day;
    
    for (i = 1; i < month; i++) {
        total += daysInMonth(i, year);
    }

    return total;
}


long long dayNumber(int day, int month, int year) {
    long long total;
    long long y = year - 1;

    total = 365 * y + y / 4 - y / 100 + y / 400;
    total += dayOfYear(day, month, year);

    return total;
}


int dayOfWeek(int day, int month, int year) {

    return (dayNumber(day, month, year) - 1) % 7;
}


void ageYMD(int bd, int bm, int by, int td, int tm, int ty,
            int *y, int *m, int *d) {
    if (td < bd) {
        tm--;
    if (tm == 0) {
        tm = 12;
        ty--;
        }
    td += daysInMonth(tm, ty);
    }
    if (tm < bm) {
        tm += 12;
        ty--;
    }

    *y = ty - by;
    *m = tm - bm;
    *d = td - bd;
}

#include <stdio.h>
#include <limits.h>

long long gcd(long long a, long long b);
long long lcm(long long a, long long b);
int isPrime(long long n);
void printFactorization(long long n);
long long eulerPhi(long long n);
long long sumOfDivisors(long long n, int *count);
int goldbach(int n, int *p1, int *p2);

int main() {
    long long a, b, g, l, n, sum, phi;
    int count, i, p1, p2;

    printf("Enter two numbers: ");
    scanf("%lld %lld", &a, &b);

    if (a <= 0 || b <= 0) {
        printf("Invalid input\n");
        return 0;
    }
    g = gcd(a, b);
    l = lcm(a, b);
    printf("gcd(%lld, %lld) = %lld, ", a, b, g);
    if (l == -1) {
        printf("lcm is too large\n");
    } else {
        printf("lcm = %lld\n", l);
    }
    printf("\n");
    printf("%lld = ", a);
    printFactorization(a);
    printf("%lld = ", b);
    printFactorization(b);
    n = a;
    phi = eulerPhi(n);
    sum = sumOfDivisors(n, &count);

    printf("%lld has %d divisors, their sum is %lld, phi(%lld) = %lld\n",
           n, count, sum, n, phi);

    printf("Perfect numbers below 10000: ");
    for (i = 2; i < 10000; i++) {
        sum = sumOfDivisors(i, &count);
        if (sum - i == i) {
 printf("%d ", i); }
    }
    printf("\nGoldbach: ");
    for (i = 90; i <= 100; i += 2) {
        if (goldbach(i, &p1, &p2)) {
            printf("%d=%d+%d ", i, p1, p2);
        }
    }
    printf("\n");

    return 0;
}

long long gcd(long long a, long long b) {
    long long temp;
    while (b != 0) {
        temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

long long lcm(long long a, long long b) {
    long long g = gcd(a, b);
    a = a / g;
    if (a > LLONG_MAX / b) {
        return -1;
    }
    return a * b;
}

int isPrime(long long n) {
    long long i;
    if (n < 2) {
        return 0;
    }
    for (i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            return 0;
        }
    }
    return 1;
}

void printFactorization(long long n) {
    long long i;
    int power, first = 1;

    if (n == 1) {
        printf("1\n");
        return;
    }

    for (i = 2; i * i <= n; i++) {
        power = 0;
        while (n % i == 0) {
            power++;
            n = n / i;
        }
        if (power > 0) {
            if (first == 0) {
                printf(" x ");
            }
            printf("%lld", i);
            if (power > 1) {
                printf("^%d", power);
            }
            first = 0;
        }
    }

    if (n > 1) {
        if (first == 0) {
            printf(" x ");
        } printf("%lld", n);
    }printf("\n");
}
long long eulerPhi(long long n) {
    long long i, result = n;
    for (i = 2; i * i <= n; i++) {
     if (n % i == 0) {
     while (n % i == 0) {
      n = n / i;
            }result = result - result / i;
        }}
    if (n > 1) {
        result = result - result / n;
    }
    return result;}
long long sumOfDivisors(long long n, int *count) {
    long long i, sum = 0;
    *count = 0;

    for (i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            sum = sum + i;
            (*count)++;
            if (i != n / i) {
                sum = sum + n / i;
                (*count)++;}
        }}
    return sum;
}
int goldbach(int n, int *p1, int *p2) {
    int i;
    for (i = 2; i <= n / 2; i++) {
        if (isPrime(i) && isPrime(n - i)) {
            *p1 = i;
            *p2 = n - i;
            return 1; }}
    return 0;
}

#include <stdio.h>
#include <math.h>

double mySqrt(double a, int *iters);
double myCbrt(double a, int *iters);
double f(double x);
double bisect(double lo, double hi, double tol, int *iters);

int main() {
    double a[4] = {2, 10, 0.0001, 1e10};
    double mine, lib, error, root;
    int i, iters, steps;

    printf("Square root comparison:\n");
    printf("a          mySqrt(a)           sqrt(a)             error       iters\n");

    for (i = 0; i < 4; i++) {
        mine = mySqrt(a[i], &iters);
        lib = sqrt(a[i]);
        error = fabs(mine - lib);

        printf("%-10g %-19.12f %-19.12f %.2e %d\n",
               a[i], mine, lib, error, iters);
    }

    mine = myCbrt(-27, &iters);
    printf("\nmyCbrt(-27) = %.12f in %d iterations (cbrt: %.12f)\n",mine, iters, cbrt(-27));
    steps = (int)ceil(log2(1.0 / 1e-10));
    printf("\nPredicted bisection steps: %d\n", steps);
    root = bisect(2, 3, 1e-10, &iters);
    printf("Root of x^3 - 2x - 5 = %.10f after %d halvings\n",root, iters);
    printf("f(root) = %.2e\n", f(root));
    return 0;
}

double mySqrt(double a, int *iters) {
    double x, old;
    *iters = 0;
    if (a < 0) {
        return NAN;
    }
    if (a == 0) {
        return 0;
    }
    x = a;
    do {
    old = x;
    x = (x + a / x) / 2;
    (*iters)++;
    } while (fabs((x - old) / x) >= 1e-15);
    
    return x;
}

double myCbrt(double a, int *iters) {
    double x, old;
    *iters = 0;
    if (a == 0) {
        return 0;
    }
    x = a;
    do {
    old = x;
    x = (2 * x + a / (x * x)) / 3;
    (*iters)++;
    } while (fabs((x - old) / x) >= 1e-15);
    return x;
}

double f(double x) {
    return x * x * x - 2 * x - 5;
}

double bisect(double lo, double hi, double tol, int *iters) {
    double mid;
    *iters = 0;
    while ((hi - lo) / 2 > tol) {
        mid = (lo + hi) / 2;
        if (f(mid) * f(lo) < 0) {
        hi = mid;
        } else {
        lo = mid;
        }
        (*iters)++;
    }
    return (lo + hi) / 2;
}

#include <stdio.h>
#include <math.h>

void swap(int *a, int *b);
void sort3(int *a, int *b, int *c);
void normalizeTime(int *h, int *m, int *s);
int floorDivMod(int a, int b, int *q, int *r);
void toPolar(double x, double y, double *r, double *deg);

int main() {
    int a = 42, b = -7, c = 19;
    int h = 1, m = 125, s = 3725;
    int q, r, i;
    int nums[] = {7, -7, 7, -7, 5};
    int divisors[] = {2, 2, -2, -2, 0};
    double radius, angle;

    sort3(&a, &b, &c);
    printf("sorted: %d %d %d\n", a, b, c);

    normalizeTime(&h, &m, &s);
    printf("%d:%d:%d -> %02d:%02d:%02d\n", 1, 125, 3725, h, m, s);

    printf("    a    b |  C /  C %% |    q    r\n");

    for (i = 0; i < 5; i++) {
        if (floorDivMod(nums[i], divisors[i], &q, &r)) {
            printf("%5d %5d | %4d %4d | %4d %4d\n",
                   nums[i], divisors[i],
                   nums[i] / divisors[i], nums[i] % divisors[i], q, r);
        } else {
            printf("%5d %5d | division by zero refused\n",
                   nums[i], divisors[i]);
        }
    }

    toPolar(-1, 1, &radius, &angle);
    printf("(-1, 1) -> r = %.4f, angle = %.1f degrees\n", radius, angle);

    toPolar(0, -2, &radius, &angle);
    printf("(0, -2) -> r = %.4f, angle = %.1f degrees\n", radius, angle);

    return 0;
}

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

void sort3(int *a, int *b, int *c) {
    if (*a > *b) swap(a, b);
    if (*b > *c) swap(b, c);
    if (*a > *b) swap(a, b);
}

void normalizeTime(int *h, int *m, int *s) {
    *m = *m + *s / 60;
    *s = *s % 60;
    *h = *h + *m / 60;
    *m = *m % 60;
    *h = *h % 24;
}

int floorDivMod(int a, int b, int *q, int *r) {
    int quotient, remainder;

    if (b == 0) return 0;

    quotient = a / b;
    remainder = a % b;

    if (remainder != 0 && ((a < 0 && b > 0) || (a > 0 && b < 0))) {
        quotient--;
        remainder = remainder + b;
    }

    *q = quotient;
    *r = remainder;
    return 1;
}

void toPolar(double x, double y, double *r, double *deg) {
    double pi = 3.141592653589793;

    *r = sqrt(x * x + y * y);
    *deg = atan2(y, x) * 180 / pi;

    if (*deg < 0) *deg = *deg + 360;
}

int factorial(int n, int d[]);

int main() {
    int n, d[3000], digits, i;
    int sum = 0, zeros = 0;

    printf("Enter a number (0-1000): ");
    scanf("%d", &n);
    if (n < 0 || n > 1000) {
        printf("Invalid input\n");
        return 0;
    }
    digits = factorial(n, d);
    for (i = 0; i < digits; i++) {
        sum = sum + d[i];
    }
    while (zeros < digits && d[zeros] == 0) {
        zeros++;
    }
   printf("\n%d! has %d digits, digit sum: %d,Trailing zeros: %d\n",n,digits,sum,zeros);
    printf("\n%d! = ", n);
    if (digits <= 200) {
        for (i = digits - 1; i >= 0; i--) {
            printf("%d", d[i]);
        }
    } else {
    for (i = digits - 1; i >= digits - 20; i--) {
        printf("%d", d[i]);
        }
        printf("...");
    }
    return 0;
}

int factorial(int n, int d[]) {
    int digits = 1, i, j, carry, result;

    d[0] = 1;
    for (i = 2; i <= n; i++) {
        carry = 0;
        for (j = 0; j < digits; j++) {
            result = d[j] * i + carry;
            d[j] = result % 10;
            carry = result / 10;
        }

        while (carry > 0) {
            d[digits] = carry % 10;
            carry = carry / 10;
            digits++;
        }
    }

    return digits;
}

int main() {
    int i, count, first, last;
    int a[] = {1, 2, 3, 4, 5, 6, 7};
    int b[] = {1, 2, 2, 3, 4, 4, 4, 7, 9, 9};
    int c[] = {1, 2, 5, 8, 13};
    int d[] = {5, 5, 9, 21};
    int search[] = {1, 4, 4, 4, 4, 7, 9, 9};
    int out[9];

    rotateRight(a, 7, 10);
    printf("rotateRight by 10: ");
    for (i = 0; i < 7; i++)
        printf("%d ", a[i]);
    printf("\n");

    count = removeDuplicates(b, 10);
    printf("without duplicates: ");
    for (i = 0; i < count; i++)
        printf("%d ", b[i]);
    printf("\n");

    count = merge(c, 5, d, 4, out);
    printf("merged: ");
    for (i = 0; i < count; i++)
        printf("%d ", out[i]);
    printf("\n");

    first = firstIndex(search, 8, 4);
    last = lastIndex(search, 8, 4);
    printf("4: first %d, last %d, count %d\n", first, last, last - first + 1);

    first = firstIndex(search, 8, 9);
    last = lastIndex(search, 8, 9);
    printf("9: first %d, last %d, count %d\n", first, last, last - first + 1);

    first = firstIndex(search, 8, 5);
    if (first == -1)
        printf("5: not found\n");

    return 0;
}

void rotateRight(int arr[], int n, int k) {
    int i, j, temp;
    if (n <= 0) return;

    k = k % n;

    for (i = 0; i < k; i++) {
        temp = arr[n - 1];
        for (j = n - 1; j > 0; j--)
            arr[j] = arr[j - 1];
        arr[0] = temp;
    }
}

int removeDuplicates(int arr[], int n) {
    int i, k = 1;
    if (n <= 0) return 0;

    for (i = 1; i < n; i++) {
        if (arr[i] != arr[k - 1]) {
            arr[k] = arr[i];
            k++;
        }
    }
    return k;
}

int merge(int a[], int na, int b[], int nb, int out[]) {
    int i = 0, j = 0, k = 0;

    while (i < na && j < nb) {
        if (a[i] <= b[j])
            out[k++] = a[i++];
        else
            out[k++] = b[j++];
    }

    while (i < na)
        out[k++] = a[i++];

    while (j < nb)
        out[k++] = b[j++];

    return k;
}

int firstIndex(int arr[], int n, int target) {
    int lo = 0, hi = n - 1, mid, ans = -1;

    while (lo <= hi) {
        mid = (lo + hi) / 2;

        if (arr[mid] == target) {
            ans = mid;
            hi = mid - 1;
        }
        else if (arr[mid] < target)
            lo = mid + 1;
        else
            hi = mid - 1;
    }
    return ans;
}

int lastIndex(int arr[], int n, int target) {
    int lo = 0, hi = n - 1, mid, ans = -1;

    while (lo <= hi) {
        mid = (lo + hi) / 2;

        if (arr[mid] == target) {
            ans = mid;
            lo = mid + 1;
        }
        else if (arr[mid] < target)
            lo = mid + 1;
        else
            hi = mid - 1;
    }
    return ans;
}
