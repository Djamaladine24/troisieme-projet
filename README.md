# troisieme-projet
Projet sur l'enregistrement des eleves pilotes .binome avec Abbass
#include <stdio.h>
#include <stdlib.h>
#include <string.h>


typedef struct {
int j;
int m;
int an;
}date;
typedef struct {
int h1;
int mn1;
int h2;
int mn2;
}duree;
typedef struct{
date d;
char a[100];
duree u;
char ins[100];
char np[100];
}vol;
void trie(vol E[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int max = i;
        for (int j = i + 1; j < n; j++) {
            if (E[j].d.an < E[max].d.an || E[j].d.an==E[max].d.an && E[j].d.m < E[max].d.m || E[j].d.an==E[max].d.an && E[j].d.m==E[max].d.m && E[j].d.j < E[max].d.j   )
                max = j;
        }
        if (max != i) {
            vol temp = E[i];
            E[i] = E[max];
            E[max] = temp;
        }
    }
}
float clcdure(int q,int g,int y,int l){
    float u;
    u=(((q*60)+g)-((y*60)+l));
    return (u/60);
};
int main()
{   int n;
    char mdp[100];
    int arr,dpt;
    printf ("BIENVENUE A VOUS CHER SURVEILLANT,VEUILLEZ LE MOT DE PASSE S'IL VOUS PLAIT\n ");
    scanf ("%s",&mdp);
    if ((strcmp (mdp,"PROJETX"))==0){
    FILE *f=NULL;
    f=fopen ("C:/Users/DJAMAL/OneDrive/Bureau/PROJET.txt","w");
    if(f!=NULL){

    printf("BIENVENUE A VOUS CHER SURVEILLANT\nVeuillez saisir le nombre d'eleves\n ");
    scanf ("%d",&n);
    vol *v=malloc(n*sizeof(vol));
    if (v==NULL){printf ("echec de l'allocation");return 1;};
    for (int i=0;i<n;i++){
    printf("BIENVENUE A VOUS CHER ELEVE PILOTE\nVeuillez remplir vos donnees de vol  dans le carnet numerique\n ");
    printf ("s'il vous plait, votre nom :\n");
    scanf ("%s",&v[i].np);
    printf ("s'il vous plait,veuillez entrer la date de votre vol\n");
    do{printf ("veuillez saisir le jour de votre vol entre 1 et 31\n");
       scanf ("%d",&v[i].d.j);
    }while(v[i].d.j>31 || v[i].d.j<1);
    do{printf (" veuillez saisir le mois de votre vol entre 1 et 12\n");
       scanf ("%d",&v[i].d.m);
    }while(v[i].d.m>12 || v[i].d.m<1);
    do{printf (" veuillez saisir L'annee entre 1980 et 2100\n");
       scanf ("%d",&v[i].d.an);
    }while(v[i].d.an>2100 || v[i].d.an<1980);
    printf ("s'il vous plait,veuillez entrer le nom de votre aeronef\n");
    scanf ("%s",&v[i].a);
    printf ("s'il vous plait,veuillez entrer le debut de votre temps de vol\n");
    do{printf ("svp veuillez saisir L'heure entre 0 et 23\n");
       scanf ("%d",&v[i].u.h1);
    }while(v[i].u.h1>23 || v[i].u.h1<0);
    do{printf (" veuillez saisir les minutes entre 0 et 59\n");
       scanf ("%d",&v[i].u.mn1);
    }while(v[i].u.mn1>59 || v[i].u.mn1<0);
    printf ("s'il vous plait,veuillez entrer la fin de votre temps de vol\n");
    dpt=v[i].u.h1*60+v[i].u.mn1;
    do{printf ("veuillez saisir L'heure entre 0 et 23 et verifiez aussi si l'heure est posterieure a l'heure de depart\n");
       scanf ("%d",&v[i].u.h2);
       printf (" veuillez saisir des minutes entre 1 et 59\n");
       scanf ("%d",&v[i].u.mn2);
       arr=v[i].u.h2*60+v[i].u.mn2;
    }while(v[i].u.mn2>59 || v[i].u.mn2<0 || arr<=dpt || v[i].u.h2>23 || v[i].u.h2<0 );
    printf ("s'il vous plait,veuillez entrer le nom de votre instructeur\n");
    scanf ("%s",&v[i].ins);
    fprintf (f,"-----ELEVE %d-----\n",i+1);
    fprintf (f,"Nom de l'eleve : %s\n",v[i].np);
    fprintf (f,"La date du vol : %d/%d/%d \n",v[i].d.j,v[i].d.m,v[i].d.an);
    fprintf (f,"Nom de l'aeronef :%s \n",v[i].a);
    fprintf (f,"temps de depart (block) : %d:%d\n",v[i].u.h1,v[i].u.mn1);
    fprintf (f,"temps d'arrivee (block) : %d:%d\n",v[i].u.h2,v[i].u.mn2);
    fprintf (f,"Temps de vol total : %.2f\n",clcdure(v[i].u.h2,v[i].u.mn2,v[i].u.h1,v[i].u.mn1));
    fprintf (f,"Nom de l'instructeur : %s\n\n\n\n\n",v[i].ins);
    }
    fprintf(f,"Liste trie d'eleves pilotes :\n");
    trie(v,n);
    for (int i=0;i<n;i++){
    fprintf (f,"-----ELEVE %d-----\n",i+1);
    fprintf (f,"Nom de l'eleve : %s\n",v[i].np);
    fprintf (f,"La date du vol : %d/%d/%d \n",v[i].d.j,v[i].d.m,v[i].d.an);
    fprintf (f,"Nom de l'aeronef :%s \n",v[i].a);
    fprintf (f,"temps de depart (block) : %d:%d\n",v[i].u.h1,v[i].u.mn1);
    fprintf (f,"temps d'arrivee (block) : %d:%d\n",v[i].u.h2,v[i].u.mn2);
    fprintf (f,"Temps de vol total : %.2f heures\n",clcdure(v[i].u.h2,v[i].u.mn2,v[i].u.h1,v[i].u.mn1));
    fprintf (f,"Nom de l'instructeur : %s\n",v[i].ins);






    }





         free (v);
         fclose(f);         }
    else { printf ("probleme d'ouverture");}
     }

    else printf ("ERREUR DE MOT DE PASSE\n");


    return 0;
}
