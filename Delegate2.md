        
    public delegate void ServerState(tcpState state);
    public event ServerState stateChange; 

    stateChange?.Invoke(tcpState.startListener);

