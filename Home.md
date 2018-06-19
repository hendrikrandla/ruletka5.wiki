## **Welcome to the ruletka wiki!**

Koostasin sellise äppi, milleks on rulett. See on mõeldud kõikidele inimestele, kes soovivad oma vaba aega veeta kui neil on vaja aega surnuks lüüa. 

Lisasin kommentaarid koodi kohta.

**MainActivity**

See klass on mõeldud ratta peal olevate numbrite jaoks ning ka ratta keerutamise animatsiooni jaoks. 

Kuna ruletti rattal on 37 sektorit ning kogu ring on 360 kraadi, teeb see 360/7 = 9,72 kraadi igale sektorile. Esimene sektor, milleks on number 32 punane, algab eelmise poole sektori pealt(number 0) ja võrdub 9,72 kraadi. Mis tähendab, et see algab 9,72/2 = 4,86 ja lõpeb 4,86 + 9,72 = 14,58 kraadi. 4,86 korrutada kolmega võrdub 14,58, mis on põhjuseks miks valisin pool sektorit 4,86 FACTOR-ina. Teades seda, arvutame kõiki sektoreid. Esimene on FACTOR-ist FACTOR-ini * 3. Teine sektor, milleks on number 15 must on FACTOR * 3 FACTOR * 5 -st ning see jätkub kõikide sektoritega. 
Ainult sektor 0 on erinev, sest see algab 360 kraadist miinus FACTOR ja lõpeb 0 kraadiga + FACTOR.
 

    

    private static final float FACTOR = 4.86f;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        button = (Button) findViewById(R.id.button);
        textView = (TextView) findViewById(R.id.textView);
        iv_wheel = (ImageView) findViewById(R.id.iv_wheel);

        r = new Random();

        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                degree_old = degree % 360;
                degree = r.nextInt(3600) + 720;
                RotateAnimation rotate = new RotateAnimation(degree_old, degree,
                        RotateAnimation.RELATIVE_TO_SELF, 0.5f, RotateAnimation.RELATIVE_TO_SELF, 0.5f);
                rotate.setDuration(3600);
                rotate.setFillAfter(true);
                rotate.setInterpolator(new DecelerateInterpolator());
                rotate.setAnimationListener(new Animation.AnimationListener() {
                    @Override
                    public void onAnimationStart(Animation animation) {
                        textView.setText("");
                    }

                    @Override
                    public void onAnimationEnd(Animation animation) {
                        textView.setText(currentNumber(360 - (degree % 360)));
                    }

                    @Override
                    public void onAnimationRepeat(Animation animation) {

                    }
                });
                iv_wheel.startAnimation(rotate);
            }
        });

    }

    private String currentNumber(int degrees){
        String text = "";

        if(degrees >= (FACTOR * 1) && degrees < (FACTOR * 3)){
            text = "32 punane";
        }
        if(degrees >= (FACTOR * 3) && degrees < (FACTOR * 5)){
            text = "15 must";
        }
        if(degrees >= (FACTOR * 5) && degrees < (FACTOR * 7)){
            text = "19 punane";
        }
        if(degrees >= (FACTOR * 7) && degrees < (FACTOR * 9)){
            text = "4 must";
        }
        if(degrees >= (FACTOR * 9) && degrees < (FACTOR * 11)){
            text = "21 punane";
        }
        if(degrees >= (FACTOR * 11) && degrees < (FACTOR * 13)){
            text = "2 must";
        }
        if(degrees >= (FACTOR * 13) && degrees < (FACTOR * 15)){
            text = "25 punane";
        }
        if(degrees >= (FACTOR * 15) && degrees < (FACTOR * 17)){
            text = "17 must";
        }
        if(degrees >= (FACTOR * 17) && degrees < (FACTOR * 19)){
            text = "34 punane";
        }
        if(degrees >= (FACTOR * 19) && degrees < (FACTOR * 21)){
            text = "6 must";
        }
        if(degrees >= (FACTOR * 21) && degrees < (FACTOR * 23)){
            text = "27 punane";
        }
        if(degrees >= (FACTOR * 23) && degrees < (FACTOR * 25)){
            text = "13 must";
        }
        if(degrees >= (FACTOR * 25) && degrees < (FACTOR * 27)){
            text = "36 punane";
        }
        if(degrees >= (FACTOR * 27) && degrees < (FACTOR * 29)){
            text = "11 must";
        }
        if(degrees >= (FACTOR * 29) && degrees < (FACTOR * 31)){
            text = "30 punane";
        }
        if(degrees >= (FACTOR * 31) && degrees < (FACTOR * 33)){
            text = "8 must";
        }
        if(degrees >= (FACTOR * 33) && degrees < (FACTOR * 35)){
            text = "23 punane";
        }
        if(degrees >= (FACTOR * 35) && degrees < (FACTOR * 37)){
            text = "10 must";
        }
        if(degrees >= (FACTOR * 37) && degrees < (FACTOR * 39)){
            text = "5 punane";
        }
        if(degrees >= (FACTOR * 39) && degrees < (FACTOR * 41)){
            text = "24 must";
        }
        if(degrees >= (FACTOR * 41) && degrees < (FACTOR * 43)){
            text = "16 punane";
        }
        if(degrees >= (FACTOR * 43) && degrees < (FACTOR * 45)){
            text = "33 must";
        }
        if(degrees >= (FACTOR * 45) && degrees < (FACTOR * 47)){
            text = "1 punane";
        }
        if(degrees >= (FACTOR * 47) && degrees < (FACTOR * 49)){
            text = "20 must";
        }
        if(degrees >= (FACTOR * 49) && degrees < (FACTOR * 51)){
            text = "14 punane";
        }
        if(degrees >= (FACTOR * 51) && degrees < (FACTOR * 53)){
            text = "31 must";
        }
        if(degrees >= (FACTOR * 53) && degrees < (FACTOR * 55)){
            text = "9 punane";
        }
        if(degrees >= (FACTOR * 55) && degrees < (FACTOR * 57)){
            text = "22 must";
        }
        if(degrees >= (FACTOR * 57) && degrees < (FACTOR * 59)){
            text = "18 punane";
        }
        if(degrees >= (FACTOR * 59) && degrees < (FACTOR * 61)){
            text = "29 must";
        }
        if(degrees >= (FACTOR * 61) && degrees < (FACTOR * 63)){
            text = "7 punane";
        }
        if(degrees >= (FACTOR * 63) && degrees < (FACTOR * 65)){
            text = "28 must";
        }
        if(degrees >= (FACTOR * 65) && degrees < (FACTOR * 67)){
            text = "12 punane";
        }
        if(degrees >= (FACTOR * 67) && degrees < (FACTOR * 69)){
            text = "35 must";
        }
        if(degrees >= (FACTOR * 69) && degrees < (FACTOR * 71)){
            text = "3 punane";
        }
        if(degrees >= (FACTOR * 71) && degrees < (FACTOR * 73)) {
            text = "26 must";
        }
        if ((degrees >= (FACTOR * 73) && degrees < 360) || (degrees >= 0 && degrees < (FACTOR * 1))){
            text = "0";
        }

        return text;
    }
}