function passValida(pass){
    let cumpleLargo = pass.length >= 5;
    let tieneMayuscula = false;
    let tieneMinuscula = false;
    let tieneNumero = false;
    for(let i = 0; pass.length; i++){
        let caracterActual = pass[i];
        if(caracterActual.charCodeAt() <= 90 && caracterActual.charCodeAt() >= 65){
            tieneMayuscula = true;
        }
        if(caracterActual.charCodeAt() <= 122 && caracterActual.charCodeAt() >= 97){
            tieneMinuscula = true;
        }
        if(caracterActual.charCodeAt() <= 57 && caracterActual.charCodeAt() >= 48){
            tieneNumero = true;
        }
    
    }
    return cumpleLargo && tieneMayuscula && tieneMinuscula && tieneNumero;
    
}
