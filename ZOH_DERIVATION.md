# Discretization of linear state space models (taken from Wiki)

Discretization transforms continuous differential equations into discrete difference equations suitable for numerical computing.

## Derivation (zero-order hold)

Start with:

$$
\dot{\mathbf{x}}(t) = \mathbf{A}\mathbf{x}(t) + \mathbf{B}\mathbf{u}(t)
$$

The matrix exponential satisfies:

$$
\frac{d}{dt}e^{\mathbf{A}t} = \mathbf{A}e^{\mathbf{A}t} = e^{\mathbf{A}t}\mathbf{A}.
$$

Premultiplying the model:

$$
e^{-\mathbf{A}t}\dot{\mathbf{x}}(t) = e^{-\mathbf{A}t}\mathbf{A}\mathbf{x}(t) + e^{-\mathbf{A}t}\mathbf{B}\mathbf{u}(t)
$$

which gives:

$$
\frac{d}{dt}\left[e^{-\mathbf{A}t}\mathbf{x}(t)\right] = e^{-\mathbf{A}t}\mathbf{B}\mathbf{u}(t).
$$

Integrating:

$$
\begin{aligned}
e^{-\mathbf{A}t}\mathbf{x}(t) - \mathbf{x}(0) &= \int_0^t e^{-\mathbf{A}\tau}\mathbf{B}\mathbf{u}(\tau)\, d\tau \\
\mathbf{x}(t) &= e^{\mathbf{A}t}\mathbf{x}(0) + \int_0^t e^{\mathbf{A}(t-\tau)}\mathbf{B}\mathbf{u}(\tau)\, d\tau
\end{aligned}
$$

Now discretize with $\mathbf{x}[k]=\mathbf{x}(kT)$ and assume $\mathbf{u}$ is constant over each timestep:

$$
\begin{aligned}
\mathbf{x}[k] &= e^{\mathbf{A}kT}\mathbf{x}(0) + \int_0^{kT} e^{\mathbf{A}(kT-\tau)}\mathbf{B}\mathbf{u}(\tau)\, d\tau \\
\mathbf{x}[k+1] &= e^{\mathbf{A}(k+1)T}\mathbf{x}(0) + \int_0^{(k+1)T} e^{\mathbf{A}[(k+1)T-\tau]}\mathbf{B}\mathbf{u}(\tau)\, d\tau \\
\mathbf{x}[k+1] &= e^{\mathbf{A}T}\left[\mathbf{x}[k]\right] + \int_{kT}^{(k+1)T} e^{\mathbf{A}(kT+T-\tau)}\mathbf{B}\mathbf{u}(\tau)\, d\tau
\end{aligned}
$$

Let $v(\tau)=kT+T-\tau$, so $d\tau=-dv$ and $\mathbf{u}$ is constant:

$$
\begin{aligned}
\mathbf{x}[k+1] &= e^{\mathbf{A}T}\mathbf{x}[k] + \left(\int_0^T e^{\mathbf{A}v}\, dv\right)\mathbf{B}\mathbf{u}[k] \\
&= e^{\mathbf{A}T}\mathbf{x}[k] + \mathbf{A}^{-1}\left(e^{\mathbf{A}T}-\mathbf{I}\right)\mathbf{B}\mathbf{u}[k].
\end{aligned}
$$

This is an exact solution to the discretization problem. In our case, the governing equation is:
$$
\begin{aligned}
C\Delta \dot{T}(t) = - \frac{1}{R}\Delta T(t) + P(t) \rightarrow\\
\Delta \dot{T}(t) = - \frac{1}{CR}\Delta (t) + \frac{1}{C}P(t) = -\frac{1}{\tau}\Delta T(t) + \frac{1}{C}P(t).
\end{aligned}
$$

After discretization, we get:
$$
\begin{aligned}
\Delta\mathbf{T}[k+1] = exp(-\frac{T_s}{\tau})\Delta \mathbf{T}[k] + R(1-exp(-\frac{T_s}{\tau}))\mathbf{P}[k]

\end{aligned}
$$