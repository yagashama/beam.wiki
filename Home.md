wget https://github.com/Lolliedieb/lolMiner-releases/releases/download/1.29/lolMiner_v1.29_Lin64.tar.gz

tar -xf lolMiner_v1.29_Lin64.tar.gz

cd 1.29

./lolMiner --coin BEAM --pool stratum+tcp://beamv3.usa-west.nicehash.com --port 3387 --user 34enAvNHk6XtzgY1da8NHcNPGmYxuZFEzR.beam --tls 0

==========================================

function ClickConnect(){
    try{
        document.querySelecor("colab-connect-button").click()
        console.log("Executando script...")
    }
    catch(err){
        console.log(err)
        console.log("Erro...")
    }
}