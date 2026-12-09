Write an event from NumPy arrays
================================

To write a particle record, create a :class:`pyhepmc.GenEvent`, then call
:meth:`~pyhepmc.GenEvent.from_hepevt` on that event. The method fills the
event in place and returns ``None``.

For example, this record contains a neutral pion at rest decaying into two
photons. Each array has one entry per particle. With ``fortran=False``,
each row of ``parents`` gives the first and last parent indices, inclusive,
counting from zero. The pion has no parents (``[-1, -1]``); both photons
have the pion as their only parent (``[0, 0]``). Pass either ``parents`` or
``children``, not both; if both are given, ``children`` is ignored.

.. code-block:: python

    import numpy as np
    import pyhepmc

    # Momenta, energies and masses in GeV
    pion_mass = 0.135
    photon_energy = pion_mass / 2
    event = pyhepmc.GenEvent()
    event.from_hepevt(
        event_number=1,
        px=np.zeros(3),
        py=np.zeros(3),
        pz=np.array([0.0, photon_energy, -photon_energy]),
        en=np.array([pion_mass, photon_energy, photon_energy]),
        m=np.array([pion_mass, 0.0, 0.0]),
        pid=np.array([111, 22, 22]),
        status=np.array([2, 1, 1]),
        parents=np.array([[-1, -1], [0, 0], [0, 0]]),
        fortran=False,
    )

Pass the populated event to the writer. Opening the file again lets you
check that the photons are connected to the pion at the decay vertex:

.. code-block:: python

    with pyhepmc.open("pion.hepmc", "w") as writer:
        writer.write(event)

    with pyhepmc.open("pion.hepmc") as reader:
        saved_event = reader.read()

    vertex = saved_event.vertices[0]
    print([p.pid for p in vertex.particles_in])   # [111]
    print([p.pid for p in vertex.particles_out])  # [22, 22]
