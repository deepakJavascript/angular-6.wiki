import { Injectable } from '@angular/core';
import { CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot, Router } from '@angular/router';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {
  planDetailSession:any;
  userData:any;
  appSettings:any;

  constructor(private router:Router) { 

    
  
    this.userData=sessionStorage.getItem("userData");
    this.userData=JSON.parse(this.userData);

    // this.appSettings=sessionStorage.getItem("appSettings");
    // this.appSettings=JSON.parse(this.appSettings);
  } 

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot):boolean 
  {
    if(this.userData)
    {
      return true;
    }
    else
    {
      this.router.navigate(['']);
      return false;
    }
  }
  }

